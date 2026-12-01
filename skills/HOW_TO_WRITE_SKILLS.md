# How to write skills

**Status:** Active
**Last updated:** 2026-12-01

A **skill** is a directory containing a `SKILL.md` entrypoint (plus optional `references/`, `scripts/`, and `examples/` subdirectories) that teaches any compatible AI agent (Claude Code, Cursor, Codex, Antigravity, Hermes, Gemini CLI) how to execute a repeatable workflow reliably.

## Folder layout

```text
skills/<skill-name>/
├── SKILL.md          Required: frontmatter + concise procedure
├── references/       Optional: checklists, schemas, deep reference docs loaded on demand
├── examples/         Optional: concrete input/output examples
└── scripts/          Optional: deterministic helper scripts (prefer Rust CLI subcommands for kept repo tooling)
```

## Frontmatter contract

Every `SKILL.md` must begin with YAML frontmatter:

```yaml
---
name: <kebab-case-name>
description: <What the skill does and exact trigger phrases/conditions for loading it.>
---
```

Rules for frontmatter:
- `name` must match the folder name in lowercase kebab-case (`knowledge-author`, not `KnowledgeAuthor`).
- `description` must name **both** capability and triggers so an agent knows *when* to activate it without reading the entire file first.

## Writing principles

1. **Keep `SKILL.md` concise and procedural.** Target under ~200 lines. Put long reference tables or schemas in `references/` and link to them only when needed.
2. **State boundaries upfront.** Include explicit **When to use** and **When NOT to use** sections so agents do not trigger the skill on unrelated tasks.
3. **Never embed project secrets or company names.** Skills in this repository must work across any managed project. Use placeholders (`<repo>`, `<stack>`, `<branch>`) or read them dynamically from `.factory/factory.yaml` / `AGENTS.md`.
4. **Fail closed on missing prerequisites.** Tell the agent to stop and ask or report a clear blocker if required files, permissions, or approvals are missing — never invent commands or guess scope.
5. **Define clear verification gates.** Every skill ends with concrete checks (`git diff --check`, link validation, test runs) and an explicit output contract.
6. **Avoid tool lock-in.** Express instructions in terms of standard operations (read files, search, run project gates) rather than one vendor's proprietary internal tool names unless the skill specifically targets a single runtime.

## Skill authoring checklist

- [ ] Copied from [`_template/SKILL.md`](_template/SKILL.md)
- [ ] Frontmatter has valid `name` (matching folder) and trigger-rich `description`
- [ ] Explicit **When to use**, **When NOT to use**, **Hard rules**, **Procedure**, and **Verification** sections
- [ ] Zero private product names, internal domains, or secrets
- [ ] All relative links inside `SKILL.md` and `references/` resolve
- [ ] Registered in [`skills/README.md`](README.md) and [`MAP.md`](../MAP.md) (if top-level)

## Navigation

- Up: [Skills](README.md)
- Template: [`_template/SKILL.md`](_template/SKILL.md)
- Contributing guide: [CONTRIBUTING.md](../CONTRIBUTING.md)
