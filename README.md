# tool-call-forcing

Agent skill: force LLMs into reliable tool calling (OpenAI-compatible `tool_calls`) in relays, 2api converters and agent harnesses.

## Why it exists

Models and relay backends without a native tools API (web-chat backends, anonymous gateways, CLI-to-API relays) drop, mangle or hallucinate tool calls. This skill encodes a **measured 66% -> 96% tool-call success turn** on a ChatGPT-web 2api gateway, cross-checked against an 81-source verification dig (vendor docs, relay repair code, benchmarks).

It gives your agent, in one load:

- the **three guarantees** model (enable / when / exact-args) and which layer of your stack can buy each;
- **12 ranked levers** that actually move success rates (multi-shape wire extraction, escape-hatch removal under `tool_choice:"required"`, fresh-state retries with re-assertion, dual-envelope parsing, continuation-turn prompts, hijack guards, fail-loud telemetry);
- an ordered **repair ladder** with two hard rules (repair structure, never string content; never fabricate empty args);
- a **two-metric test protocol** (parse success + semantic correctness) with one-command harnesses that work against *any* OpenAI-shaped endpoint;
- the traps: tools + json_schema on one generation can suppress tool calls to 0% (Constraint Tax), the serving layer alone shifts results ~55 pts, forced grammars delete the "no tool needed" answer.

## What is inside

```
SKILL.md                                  <- the playbook
references/case-study-chatgpt2api-cf.md   <- full 66->96 anatomy incl. 5-row mapping table + retry policy
references/tool-call-sources.md           <- 81 verified sources, tiered
references/corpus/*.jsonl                 <- raw machine-readable research rows (5 tracks)
```

## Install (one command)

```sh
git clone --depth 1 https://github.com/dumbzombies/tool-call-forcing <your-agent-skills-dir>/tool-call-forcing
```

Wherever your agent scans for `SKILL.md`-style skill folders, e.g.:

- **Hermes**: `<hermes-home>/skills/` (default profile: `/opt/data/skills/`)
- **Claude Code**: `~/.claude/skills/`
- **opencode**: `~/.config/opencode/skills/`

Rescan/restart the agent, then ask it to list skills - `tool-call-forcing` should show up.

## Provenance

Built by digging 81 sources live on 2026-12-01 (arXiv papers, vendor docs, relay maintainer issue threads, benchmark CSVs); load-bearing rows re-verified by title/issue/page. See `references/tool-call-sources.md` for per-row verification labels ([V] re-verified / [C] child-verified).

MIT licensed.
