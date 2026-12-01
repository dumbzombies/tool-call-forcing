---
name: tool-call-forcing
description: "Use when making LLM tool calls reliable in relays/2api."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [Research, LLM, Relays, Tooling]
    related_skills: [deep-dig, web2api-forge, llm-compat-proxy, web-app-reverse-engineering]
---

# Tool-call forcing — make any model/relay emit reliable OpenAI tool_calls

Proven playbook for getting parseable, correctly-argued tool calls out of models or backends with no native tool-calling API, and for hardening a relay's tool-call success rate. Forged from a measured 66%→96% turn (case study in `references/case-study-chatgpt2api-cf.md`) plus an 81-source verification dig (`references/tool-call-sources.md`).

## When to Use

- Wrapping a model/backend without a native tools API (2api relay, web-chat backend, agent harness) so agents get OpenAI-compatible `tool_calls`.
- A relay's tool-call success rate is low or unmeasured and needs a repair/measurement plan.
- Deciding between prompt emulation, API-level `tool_choice` forcing, and grammar/schema enforcement for a given model+stack.

Not for: single API-vendor calls you can constrain natively with one `tool_choice` parameter — read §"three guarantees" then use R1-style native forcing; skip the relay gymnastics.

## The three guarantees

1. **G1 enable** — model *can* emit a parseable call: prompt emulation (§2).
2. **G2 when** — a call *must* happen: `tool_choice` forcing at the API layer when it exists; prompt-level equivalent otherwise.
3. **G3 exact** — arguments are schema-valid: schema/grammar enforcement, repair ladder, or retry.

Pick what the stack controls. If you own the *service* of an API (OpenAI/Anthropic/Gemini/Mistral/Groq): use native `tool_choice` + `strict` first. If you own the *sampler* (llama.cpp/vLLM/SGLang/TensorRT): grammar enforcement (`tool_choice:"required"` is a documented guarantee there). If you only own the *prompt* (2api relay over a web/chat backend — the common case): everything below.

## The lever playbook (ranked by measured impact in the case study)

1. **Multi-shape extraction table.** Backends report tool intent on several wire shapes; map EACH in priority order and take the first row that yields a name+args: recipient-addressed frames → `{name, parameters}` content blocks → native tool_calls metadata → carrier JSON at ANY offset in the reply (prose-then-payload is a real failure shape) → truncated prefix salvage (byte-exact, never invents chars). Guard with a declared-tools set; unknown names are never calls. See `toolCallFromUpstreamFrame` in the case study.
2. **Remove the escape hatch under mandatory choice.** `tool_choice:"required"`/named with a prompt that still says "answer in plain text if you can" is a contradiction and produces prose-then-apology refusals. Swap the escape clause for "a plain-text answer is never acceptable this turn" only when choice is mandatory; keep it for `auto` (otherwise the model over-calls: When2Tool showed prompt-only suppression also kills necessary calls).
3. **Retry on fresh state with re-assertion.** On a contract-failed reply, retry the whole turn (fresh device/session upstream — identical state can repeat the same failure), with a re-assertion block appended: "MANDATORY FUNCTION CALL (ENFORCED): your next message MUST be exactly one line of: {"tool_calls":[{"name":"<tool>","arguments":{}}]}. A prose reply is discarded." Fail LOUD (502) when the retry budget is spent; never ship prose that silently dropped the caller's tool call.
4. **Accept both envelopes.** Strong protocol: `{"tool_calls":[{"name","arguments"}]}`. Weak models regress to the 2407.04997 dictation shape `{"tool":"<name>","parameters":{…}}` — accept and normalize it too, plus its truncated-prefix salvage path. Order: parse raw text first, then a think-scrubbed COPY (never ship the scrub as content).
5. **Parse defensively.** Any-offset balanced-object scan (string/escape-aware so braces in argument values don't end the scan); reject the whole reply if ANY carrier entry is malformed (prose is never a call); size-cap (8KB); buffer mid-stream until the carrier closes (an unterminated carrier still growing must NOT flush as text) and drain at turn end.
6. **Reasoning-block scrub on the parse copy only** — strip `think`/`thinking` tag pairs (also unclosed) before candidate extraction; the shipped content is untouched. Case study credits comfyui_LLM_party's think-strip.
7. **Continuation-turn prompt.** A turn following `role:"tool"` gets a DIFFERENT system prompt: "PRIMARY TASK: synthesize the tool result into the answer; only call another tool if the result is insufficient" with its own mandatory-rewording. Feeding the same always-calling prompt after a result loops the model.
8. **Block backend-tool hijack.** If the backend has its own web/search tool, tool protocol turns default the toggle OFF; a backend-search reply on a tool-result turn is a contract violation → retry; on other turns the toggle stays advisory (document it).
9. **Empty-turn handling.** A backend that ends a turn with NO text and NO call (observed after an empty upstream search) must be retried like a refusal — otherwise the agent loop dead-ends on a silent 200.
10. **Validate tool schemas before calling the upstream.** Non-array / non-function / unnamed entries are 400 `invalid_request_error` on `param:"tools"` BEFORE burning an upstream turn. Silent skips used to switch the entire tool path off and answer tool requests in prose.
11. **Observability as a feature.** Record per turn: which shapes were seen, why mapping failed (`mapped:recipient|function_block|inline_json`, `unmapped:unknown_recipient|unparseable`, `flush:prose`) and expose it as response meta/headers AND a harness that replays a measured scenario set. Percentages instead of vibes.
12. **Single-line oneline JSON in examples, and type hints.** Measured: oneline 62.5% vs pretty-print 43.75% (and −41% tokens); one-call-per-turn discipline (parallel calls crater small models). Show worked examples with FAKE tools (never available), one per type, plus a type-notice line ("strings in quotes, numbers/booleans unquoted, exact parameter names from the schema").

## Prompt skeleton (relay-side, G1+G2 by wording)

```
[SYSTEM TOOL PROTOCOL]
You have access to these tools (REAL, CALLABLE, system-provided):
- <name>(<one-line json-schema>) -> <description>   <- keep the full schema JSON, one line per tool, schema flat/dotted keys OK
TOOL RESULTS are authoritative; never replace them with your own knowledge.
If—and only if—fully answerable without any tool: answer in plain text.      [required/named turn: "A plain-text answer is never acceptable this turn."]
MANDATORY ACTION clauses per tool_choice ... escape clauses only for auto ...
TOOL CALL FORMAT (your entire reply, one line, raw JSON, machine-parsed):
{"tool_calls":[{"name":"<tool>","arguments":{...}}]}
WORKED EXAMPLE (the example tools are NOT actually available): two fake tools (e.g. get_weather, set_reminder), each followed by an exact one-line emit
Notice: strings in quotes, numbers/booleans unquoted, exact parameter names from the schema.
When you have enough information from tool results, respond directly; stop calling.
```

## Repair ladder (post-hoc, last resort — ordered)

Raw JSON.parse → fenced-block extraction → bracket balancing/completion (LiteLLM `parse_tool_call_arguments` pattern) → split concatenated objects (provider glue bug) → json_repair lib → ONE re-prompt with {instructions, bad output, error} → THEN the full turn retry with re-assertion. Two hard rules from the record: (a) regex-based repair that edits string literals silently corrupts values (langchain4j #7258; n8n saw 1-in-50 failures) — repair the STRUCTURE, never the content; (b) never fabricate `{}` arguments for non-JSON bytes (fabricated tool use is a measured agent failure class).

## Measure it — or it didn't happen

Two metrics, always: **parse success** (call extracted, wire-valid args) and **semantic correctness** (right tool, right args, against labeled cases). Publish both; a 96% parse rate can hide a wrong-tool rate. Runnable harnesses:
- Any OpenAI-shaped endpoint: `Deep-Sixed/toolcall-bench` (`npm run bench -- --url http://127.0.0.1:8080`), `OpenRouterTeam/benchmark-harness` toolcall-formats (135 cases, 27 scenarios × 5 schema encodings + schema fuzz), `herinpatel15/toolcallbench` (`pip install toolcallbench`, scored by real pytest, no judge).
- Offline academic: `bfcl-eval` (PyPI, subsets via `--test-category`), `agenthallu-bench` (validator that catches fabricated tool use — heuristics overread it by ~58 pts), `when2tool` (`./run_pipeline.sh <model>`), `epfl-dlab/jsonschemabench` (JSON validity incl. Glaive-2K function-call arg schemas).
- Relay translation suites to copy: LiteLLM `tests/e2e/llm_translation/` (70 files, round-trip tool-call translates/reassembles), new-api Go `relayconvert/toolconv/policy_test.go`.
- Case study's own gate: `stress_test.sh` style acceptance (continuation turns, turn-shape headers, retry-after, tool-choice honoured) + a model identity probe before blaming the relay (backend model mismatch is a classic false signal).

## Measured reference points (verified live 2026-12-01)

| Delta | What moved it | Source |
|---|---|---|
| 66→96% | prompt levers + 5-row extraction + retries (case study) | vault refs (private fork) |
| <20%→~100% | vLLM chat-template/parser bugs fixed (not model ineptitude) | blog.vllm.ai 2025-10-28 Kimi K2 |
| 92→100% | one vLLM 0.31 constrained-decoding flag | ubicloud.com blog |
| 53→99% | guardrail proxy around an 8B model | HN 48192383, forge repo |
| 24→98% | agent graph/plan-then-execute over plain loop | xpander via Wayback |
| 30→78% | schema flattening + prompt work (50-case bench, code out) | ComposioHQ benchmark repo |
| 68→85…89% | description disambiguation, 2 worked examples/tool, meta-tool | dev.to gabrielanhaia (100-case eval) |
| 74.5-p swing | same model, 26 prompt-format configs (BFCL) | gorilla leaderboard |
| 96% @4B | frame tool-calling as instruction-following, not tool syntax | arXiv 2608.22472 (cites 2407.04997) |

## Pitfalls

- **Constraint tax**: tools + `response_format:{"type":"json_schema"}` on the SAME generation can drive tool invocation to 0% while JSON compliance stays 100% (arXiv 2606.25605; SGLang/vLLM) — two-pass (constrain args only after the tool decision) restores it. Never prove "forced calling broke" from a config that did both at once.
- **Serving-layer confounds**: the SAME checkpoint across engines shifts tool-call estimates ~55 pts (arXiv 2609.26693) — attribute to the stack only across an A/A on one stack.
- **Forcing a call removes abstention**: a grammar over tool names deletes the "no tool needed" answer (arXiv 2608.13959). Constrain shape, not willingness, on side-effect tools.
- **Tool description text beats the system prompt at selection time** (Adaline tau-bench postmortem) — spend prompt effort on the per-tool description + negative constraints ("when NOT to use"), 2 examples per tool; >15 tools → break-even against a meta-tool router.
- **Parallel calls are the small-model crater**: single call per turn (`parallel_tool_calls:false` or wording) beats parallel categories; emulation parallel 37.5% vs 75.0% single.
- **Language mismatch**: prompt/tool naming in English while users write another language costs ~+7.5 tool-use accuracy to fix by asking for user-language output (arXiv 2608.11715, ~30% residual failures are ALM-caused).
- **BFCL numbers carry caveats** (Epoch AI rates v4 "Flawed", 48% defect rate; state-only grading rewards destructive over-calls) — use for ordering, not absolution.
- **When dispatching children/agents to work on these templates, never include literal angle-bracket tool tags in dispatch text** — they read as unexpanded template markers; describe them in words.

## Sources

Full verified corpus: `references/tool-call-sources.md` (81 items, vault copy at `/opt/data/research/corpus/forcing-tool-calling/*.jsonl`). Case study: `references/case-study-chatgpt2api-cf.md`. Longer conceptual writeup: `/opt/data/research/writeups/forcing-tool-calling.md`.
