# Agent Skills

Multi-agent development workflow skills for Claude Code.

## Skills

| Skill | Trigger | Purpose |
|---|---|---|
| `agent-phase-loop` | "continue", "start next phase", "read active-context.md" | Phase-driven builds from specs in `.planning/phases/`. Codex implements, Gemini reviews every phase. |
| `agent-remediate-loop` | "fix open issues", "resolve tech debt", `/agent-remediate-loop` | Fixes backlog items. Routes each to Codex, evaluates with Gemini, archives resolved. |
| `agent-review-loop` | "review codebase", "run triage", `/agent-review-loop` | Full codebase review. Dispatches Codex + Gemini + Copilot in parallel, deduplicates findings, classifies into backlogs. |
| `llm-install` | `/llm-install <MODEL_URL>` | Install a model into local Ollama with practical quantization, verify availability, sync Continue config. |

## Typical workflow

```
agent-review-loop          ← discover issues → .planning/open-issues.md etc.
agent-remediate-loop       ← fix CRITICAL/HIGH findings
agent-phase-loop           ← build next feature phase from specs
agent-review-loop          ← verify clean before shipping
```

## Install

```bash
claude plugin marketplace add buymeagoat/agent-skills
claude plugin install agent-skills@agent-skills
```
