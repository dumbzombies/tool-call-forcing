# Case study — chatgpt2api-cf: 66% → 96% tool-call success

Private fork `dumbzombies/chatgpt2api-cf` (created 2026-12-01) of upstream `6Kmfi6HP/chatgpt2api-cf` (public, 15★/17 forks, no license, TypeScript/Hono on Cloudflare Workers, reverse-engineered anonymous ChatGPT Android API; created 2026-09-03).

Fork commit: `93782e9` "Tool-call prompting levers, catalog cleanup, bearer auth, custom domain, streaming fix". Delta: `src/toolcall.ts` 18,702→44,967 B; `src/toolcall.test.ts` 18,511→37,054 B; new `stress_test.sh` (19 KB acceptance harness), `model_probe.sh` (9 KB identity probe); index.ts +20 KB.

## What the upstream already did (still worth copying)

- Compiled tool protocol into the system message (upstream has NO tools field): tools + single-line oneline JSON reply convention, strict-parsed, translated to OpenAI wire.
- Adherence wording principles (2026-09-15 empirics): tools framed as REAL system-provided tools; "you have ZERO knowledge of your own for tool-covered things"; single-call-up-front directive matching `selectSingleToolCall` (execution drops extras anyway, so ask for one).
- Truncated-carrier artifact policy: text starting `{"tool_calls":[` that never parses is never an answer (audit tag: `audit:truncated-tool-json-leak`).
- Streamed tool-call buffering (commit 0242eb8): buffer tool calls up to parser limit instead of flushing as text.

## The fork's levers (each independently testable)

1. **toolChoiceMandatory + escape-hatch removal** — `required`/named swap the "plain text if fully answerable" clause for "A plain-text answer is never acceptable this turn." Observed failure mode it kills: model answers prose then apologises.
2. **WORKED EXAMPLE block** — get_weather/set_reminder fake tools, two emit lines, plus the type-notice (strings quoted, bare numbers/bools, exact schema names). Explicit "the example tools are NOT actually available".
3. **reassert (Fix A4)** — attempt-2 re-assertion block: "MANDATORY FUNCTION CALL (ENFORCED): Your next message MUST be exactly one line of this shape… A prose reply is discarded and the request fails with an error." Retries run on fresh devices ≤3 attempts (identical device state can repeat the same upstream failure) for BOTH non-stream and stream.
4. **Continuation prompt (selectPromptForTurn / mustAnswerFromToolResult)** — after a `role:"tool"` message: "PRIMARY TASK: Synthesize that tool result… ONLY if the tool result is insufficient… call a different tool." Its own mandatory rewordings for required/named. Also fixes the upstream search toggle overriding tool results with web data.
5. **Dual-envelope parse** — accepts the paper's `{"tool":…,"parameters":…}` dictation envelope (comment cites arXiv 2407.04997) next to the carrier `{"tool_calls":[…]}`, plus its truncated-prefix and mid-string salvage (​byte-exact JSON escape handling; a salvage never invents characters).
6. **scanInlineToolCall** — carrier JSON at ANY offset (prose-then-payload failure shape), balanced-object scan (string/escape-aware), last well-formed carrier wins, truncation salvage off mid-stream (buffer, drain at turn end).
7. **toolCallFromUpstreamFrame — 5-row mapping table** with declared-tools guard and non-fabricating argument normalization: recipient frames → {name,params} content block → native tool_calls metadata arrays → inline JSON (rows 4/5) → none (prose). `isWebToolName` never maps the backend's own web tool.
8. **ReconSignals + fail-loud** — per-request wire/reason record surfaced as meta + `x-recon-reason` header; mapped/unmapped taxonomy; 502 on exhausted retries instead of prose that silently drops a tool call.
9. **Empty-turn retry** — upstream ends turns empty when its own web search returns nothing; empty 200s are retried like refusals.
10. **tools validation 400 before upstream** — non-array/non-function/unnamed entries rejected (`param:"tools"`); a silent skip used to switch the tool path off entirely.
11. **search hijack guard** — tools ⟹ `search` defaults false; `web.run` on a tool-result turn = contract violation → retry; otherwise advisory only.
12. **scrubThinkBlocks** — `think`/`thinking` tag-pair stripper (incl. unclosed) applied to the parse COPY only; comment credits comfyui_LLM_party's think-strip.

## The measured residue (ceiling)

`unmapped:unknown_recipient` is turn-level upstream nondeterminism, not device state: 98-frame Wrangler tail / 7 correlated turns showed a 502-turn emitting `functions.exec` commentary with EMPTY parts, then a prose-refusal final frame with NO tool payload in any channel — nothing to map, no device remedy, retry-only recovery. Identical device IDs also served 200 tool_calls turns. This is the residual 4%: not promptable away.

## Measurement gate

`stress_test.sh`: continuation turns, `x-turn-shape`, `x-retry-after-ms`, `x-tool-choice-honoured` asserted per scenario; `model_probe.sh`: identity/self-ID, `x-upstream-model` header, capability fingerprint before blaming the relay. Parser: 37 KB of unit tests incl. truncation-salvage cases.

## Transfer notes

- The same lever set applies to any web/chat-backend relay (gemini-web-to-api, claude-bridge, CLI-family proxies): the 5-row table generalizes to "enumerate the backend's real wire shapes first".
- LiteLLM/new-api/one-api issue threads (see tool-call-sources.md) are the failure-mode catalogue for OpenAI↔Claude tool conversion if the relay also exposes Anthropic shapes.
