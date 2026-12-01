# Skills and MCP tooling

**Status:** Active
**Last updated:** 2026-12-01

Guidelines for designing portable agent skills and Model Context Protocol (MCP) tools so agents act reliably without bloating context or leaking credentials.

## When to build a skill vs an MCP tool

| Mechanism | Use when | Keep out of it |
|---|---|---|
| **Skill (`SKILL.md`)** | You want to encode repeatable workflows, decision trees, checklists, or command recipes | Secrets, mutable project status, huge dumps of raw API docs |
| **MCP server / tool** | The agent needs structured, authenticated runtime access to external state (APIs, databases, devices) | Unbounded side effects without schema validation or audit logging |
| **CLI subcommand (`pf`, scripts)** | Deterministic build, check, or transformation logic belongs in tested code | Interactive prompt guesswork |

## Designing reliable MCP tools

1. **Narrow, typed contracts:** Prefer explicit parameters and structured JSON outputs over free-form shell passthroughs.
2. **Idempotent reads vs guarded mutations:** Clearly separate read-only discovery tools from mutating tools; validate preconditions before mutating shared state.
3. **Bounded responses:** Paginate or summarize large payloads so a single tool call never exhausts the agent context window.
4. **Actionable errors:** Return structured failure reasons and recovery hints instead of raw stack traces alone.
5. **Credential isolation:** Pass credentials via environment/secret stores at server launch, never via model prompts or checked-in fixtures.

## Authoring portable skills

Follow [HOW_TO_WRITE_SKILLS.md](../../skills/HOW_TO_WRITE_SKILLS.md) and start from [`../../skills/_template/`](../../skills/_template/SKILL.md):
- Keep `SKILL.md` focused and procedural (trigger conditions, step-by-step checks, verification).
- Split heavy domain examples into `references/` and `examples/` loaded only when needed.
- Never hardcode local machine paths or company-internal hostnames in shared skills.

## Navigation

- Up: [AI stack](README.md)
- Related: [safety-and-trust.md](safety-and-trust.md) · [agent-instructions.md](agent-instructions.md)
