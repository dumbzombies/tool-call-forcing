# Verified source corpus — tool-call forcing (81 items, verified 2026-12-01)

Raw machine-readable corpus: `/opt/data/research/corpus/forcing-tool-calling/*.jsonl` (5 tracks × verified lines). Verification legend: [V] = parent re-verified live (arXiv title, repo live, or page headline grep); [C] = child-verified only (treat numbers as claimed-but-sourced).

## Case-study lineage
- [V] arXiv 2407.04997v1 (anchor paper) — https://arxiv.org/abs/2407.04997
- [V] comfyui_LLM_party (2.4k★, AGPL) — https://github.com/heshengtao/comfyui_LLM_party ; think-strip credited in case study
- [V] 6Kmfi6HP/chatgpt2api-cf (15★) — https://github.com/6Kmfi6HP/chatgpt2api-cf ; fork dumbzombies/chatgpt2api-cf (private)

## Relay repair layers (proven, with code paths)
- [V path] LiteLLM tool_call_json_repair.py — parse_tool_call_arguments, split_concatenated_json_objects, salvage_concatenated_tool_arguments — https://github.com/BerriAI/litellm/blob/main/litellm/litellm_core_utils/prompt_templates/tool_call_json_repair.py (also factory.py sanitize/repair family; PR #49183 streaming index fix)
- [C] new-api (52.8k★) PR #5543 keep tool_use on empty args + relayconvert fix series — https://github.com/QuantumNous/new-api/pull/5543
- [C] one-api #1572 (tool_call_id stripped), #2472 (Anthropic 2nd-turn 400s/v0.6.10) — https://github.com/songquanpeng/one-api/issues/2472
- [C] uni-api #65/#159; CLIProxyAPI #8576 ID-drop (commit eca8285); Higress #4284; gemini-web-to-api #96 (empty arguments)
- [C] claude-code-router Tool Mode (TooluseTransformer, tool_choice=required + synthetic ExitTool) — https://github.com/musistudio/claude-code-router ; musistudio/llms (17 transformers)
- [V repo] pi #6179 tool-call-repair blueprint (vendor: 1M+/1T tok across 32 models) — https://github.com/earendil-works/pi/discussions/6179
- [V repo] json_repair 5,144★ / jsonrepair 2,418★ bolt-ons — https://github.com/mangiucugna/json_repair
- [C] CAUTION langchain4j #7258: regex repair corrupts string literals; n8n #16253: 1-in-50 parse failures
- [C] smoltalk PR #76: provider stringifies nullable args (safeParse + retype fix)

## Shape-enforcement servers
- [C] SGLang structural_tag on OpenAI endpoint + tool_choice required = EBNF grammar — https://docs.sglang.io/docs/advanced_features/structured_outputs
- [C] XGrammar-2 in vLLM PR #40894 (2026-05-04) + parallel fix, TensorRT-LLM PR #3266-era guided decoder, MLC blog 80× compile — https://blog.mlc.ai/2026/05/04/xgrammar-2-fast-customizable-structured-generation
- [V repo] Bifrost 10.1k★ gateway (translation ≠ enforcement proof, issue #8058) — https://github.com/maximhq/bifrost
- [C] FastFlowLM PR #790: tool_choice/parallel/response_format→decode constraints (AMD); Baseten Briton logit-bias state machine (100% claim) — baseten.co blog
- [V repo] small forcing/normalizing proxies: KochC/opencode-llm-proxy (92★), ziozzang/llm-toolcall-proxy (62★), eppen/toolproxy (400-line, 0 deps), thomasgauthier/universal-tool-use (Pydantic loop), parkervg/grammar-guide (speculative grammar over any black-box API)
- [V] Constrain-Tax arXiv 2606.25605 — tools × response_format ⇒ 0% tool invocation at 100% JSON compliance; two-pass restores 100% — https://arxiv.org/abs/2606.25605
- [V] REALM@EMNLP arXiv 2609.26693 — serving layer shifts estimates ~55 pts — https://arxiv.org/abs/2609.26693
- [V repo] tool-eval-bench (104 scenarios, 15 stacks) — https://github.com/SeraphimSerapis/tool-eval-bench

## Measured writeups (the analogues of 66→96)
- [C] vLLM Kimi K2 debug: out-of-box <20% → ~100% (template/parser fixes) — https://blog.vllm.ai/2025/10/28/Kimi-K2-Accuracy.html [V page fetched]
- [C] Ubicloud: 92%→100% via one vLLM 0.31 flag; HN 172 pts — https://www.ubicloud.com/blog/fixing-tool-call-accuracy-in-vllm [V page; both 92%/100% present]
- [C] Forge guardrails 8B: 53→99% task completion; HN 687 pts; repo antoine zambelli/forge [V repo live]
- [C] Composio: baseline 30% avg (3×50-case, temp 0) → 78% via schema flattening + prompt work; code out — https://blog.composio.dev/gpt-4-function-calling-example/ [V page exists] + ComposioHQ/Composio-Function-Calling-Benchmark [V repo]
- [C] xpander Agent Graph 24→98% multi-step, −31.5% tokens (Wayback 2025-11-10; HN 42265226)
- [C] Gabrial Anhaia dev.to: 100-case eval, patterns 68→79→85→89% — dev.to/gabrielanhaia
- [C] Braintrust LLaMA-3.1 tools recipe: 8B 12/60 unparsable; 70B 0-parse-error beat 405B/GPT-4o — braintrust.dev cookbook
- [C] dottxt-adjacent M×N wire-format contract post (thetypicalset.com; HN 47704729, 159 pts)
- [C] OpenAIRouter relay-scene guide (CN): unimplemented tool_choice:required → prompt-layer fallback; per-vendor matrix — https://openairouter.net/blog/ai-api-function-calling-tool-use-guide-2026
- [C] Qwen 3.5 fix-log thread (43 pts), Gemma 4 llama.cpp thread (210 pts, PR #21418), DeepSeek v4 Flash PR #26269 (103 pts), "local tool calling consensus" thread (141 pts/183 c)
- [C] Needle distillation (26M-121M tool-calling models; HN 776 pts; cactus-compute/cactus)
- [C] Mirascope XML-wrapper pattern for pre-native-FC (HN 39770565)

## Weak-model fixes (fine-tunes, data, prompt-level)
- [C] xLAM-2-8b-fc-r 46.68%/70.0% multi-turn vs Qwen3-8B-FC 42.57%/41.8%, Llama-3.1-8B 25.83%/11.1% — HF Salesforce/Llama-xLAM-2-8b-fc-r
- [C] Hammer2.1: 90.12% irrelevance refusal (+47 vs base); ToolACE-8B 42.44% (ICLR25); functionary medium-v3.1 SGD 88.11% vs GPT-4o 82.75%; Athene-V2-Agent (+18% FC, 72B)
- [C] Datasets: APIGen-60k → BFCL #1; APIGen-MT-5k (⅟₁₂ data, τ +18); When2Call+RPO (F1 34.8→66.1, arXiv 2504.18851 [V]); ToolMind 2511.15718 [V] (superset corpus, τ +10.9..+14.2)
- [V] Breeze-7B recipe study arXiv 2412.01130 (role placement +10 relevance; IF-blend +10.8 AST; +25.8 synthetic no-call relevance)
- [V] ALM/language paper 2608.11715 (+7.5 ALC prompt-only; ~30% residual failures ALM-caused)
- [V] IFFC 2608.22472 — instruction-following framing: 4B 96.0% > GPT-5.2 72.9%; cites the anchor paper
- [V] Format sensitivity: BFCL 26-config 74.5-p swing; oneline 62.5% vs pretty 43.75% (−41% tokens) — gorilla leaderboard
- [V repos] adoption proof of fake-tools+strict-envelope practice: smolagents 30.6k★, langchain 150.2k★, OpenHands 94.7k★, 3 verbatim comfyui forks

## Eval harnesses (run today)
- [V repo] bfcl-eval (PyPI 2026.3.23, subsets --test-category/--run-ids); bfcl v4 current state — https://github.com/ShishirPatil/gorilla
- [V repo] Trustworthy-ML-Lab/when2tool (run_pipeline.sh); bhaskargurram-ai/agenthallu-bench (agentprop validator, 63.4%→5.6% gap) — fabricated-call detector for your own traces
- [V repo] OpenRouterTeam/benchmark-harness (135 toolcall-formats + schema fuzz, bun); Deep-Sixed/toolcall-bench (any endpoint, published local results)
- [V repo] herinpatel15/toolcallbench (pip, pytest-scored, 14 failure types); devtyagi3909/tool-call-bench (LiteLLM-based, boundary-leakage metric; GLM 11.4%→0.0% multi-turn leak)
- [V repo] LiteLLM tests/e2e/llm_translation (70 files), new-api relayconvert/toolconv/policy_test.go
- [C] autoevals ValidJSON/JSONDiff (zero-key), jevals (ToolChoice/ToolCallF1/ArgumentValidity on traces.jsonl), deeppavlov/mcp-evals
- [V dead] Portkey guardrails repo (404, SaaS-only), Galileo (SaaS), arize-phoenix (no tool-call metric), CAREFUL-Bench code NOT out, When-Agents-Fail 2601.16280 no code

### Verification status note
Parent spot-checks covered: all 7 new arXiv titles (live abs pages), 16 GitHub repos live (one intended HF-card check mis-targeted; card exists on huggingface.co), LiteLLM repair path, vLLM-Kimi + Ubicloud + Composio page fetches with headline strings present, Forge repo. HN Algolia item API was blocked from this host at check time; HN evidence stays [C].
