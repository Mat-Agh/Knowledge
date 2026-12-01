# Contributing to Knowledge

**Status:** Active
**Last updated:** 2026-12-01

This guide instructs both **humans** and **AI agents** how to add, rewrite, update, and organize knowledge documents, templates, and skills in this repository.

Read [PHILOSOPHY.md](PHILOSOPHY.md) first so you understand *why* the repository is structured this way.

## 1. Where new material goes

| You want to add or update… | Put it under… | Start from template |
|---|---|---|
| Stack-specific engineering or domain knowledge | `stacks/<stack>/` (or `stacks/<stack>/<subtarget>/`) | [`templates/TEMPLATE-knowledge-doc.md`](templates/TEMPLATE-knowledge-doc.md) |
| Cross-cutting principles, API, security, or CI/CD | `shared/<area>/` | [`templates/TEMPLATE-knowledge-doc.md`](templates/TEMPLATE-knowledge-doc.md) |
| A step-by-step workflow or operational guide | `stacks/<stack>/` or `shared/` | [`templates/TEMPLATE-guide.md`](templates/TEMPLATE-guide.md) |
| A quality or review checklist | `stacks/<stack>/` or `shared/` | [`templates/TEMPLATE-checklist.md`](templates/TEMPLATE-checklist.md) |
| A stack-specific document template | `stacks/<stack>/templates/` | [`templates/TEMPLATE-template.md`](templates/TEMPLATE-template.md) |
| A repository-wide contribution template | `templates/` | [`templates/TEMPLATE-template.md`](templates/TEMPLATE-template.md) |
| A reusable AI agent skill | `skills/<skill-name>/` | [`skills/_template/SKILL.md`](skills/_template/SKILL.md) and [`skills/HOW_TO_WRITE_SKILLS.md`](skills/HOW_TO_WRITE_SKILLS.md) |
| A new stack or subfolder index | `<folder>/README.md` | [`templates/TEMPLATE-stack-readme.md`](templates/TEMPLATE-stack-readme.md) or [`templates/TEMPLATE-folder-readme.md`](templates/TEMPLATE-folder-readme.md) |

### Do NOT put here

- Project-specific state (`CURRENT_STATE.md`, sprint plans, feature specs, service inventories, database ERDs for a single product).
- Company-internal hostnames, private URLs, private repository links, employee names, tokens, or secrets.
- Unverified guesswork or AI-generated boilerplate for stacks not yet backed by real practice — keep unfilled areas as explicit scaffolds until earned.

## 2. How to add or update a knowledge document

1. **Locate the owning folder** in [MAP.md](MAP.md). Check whether an existing page already covers the topic — prefer updating the owning page over creating a duplicate.
2. **Copy the template**: start from [`templates/TEMPLATE-knowledge-doc.md`](templates/TEMPLATE-knowledge-doc.md) (or `TEMPLATE-guide.md` / `TEMPLATE-checklist.md`). Delete all `<!-- hint -->` comments before committing.
3. **Fill the required metadata header**:
   - Title: `# <Title>`
   - `**Status:** Active | Scaffold | Superseded`
   - `**Last updated:** YYYY-MM-DD`
4. **Write clearly for humans and agents**:
   - Lead with the rule or summary first; put rationale and examples below.
   - Use tables for rules, mappings, and comparisons; use fenced code blocks with language tags for commands and snippets.
   - Use `<placeholder>` tokens (`<product>`, `<service>`, `<base-package>`, `<port>`) for project-specific values.
   - State prohibitions explicitly ("Never …", "Must not …").
   - Use inline Mermaid blocks (`flowchart`, `sequenceDiagram`, `stateDiagram-v2`, `erDiagram`) instead of external images; quote labels with punctuation (`A["Label (note)"]`).
5. **Link, never copy**:
   - Cross-link related pages with relative paths (`../../shared/security/cryptography.md`).
   - Never copy rules from `shared/` into `stacks/`.
6. **Update the indexes in the same commit**:
   - Update the containing folder's `README.md`.
   - If you added a major topic or new folder, update the parent stack `README.md` and [`MAP.md`](MAP.md).

## 3. How to write and maintain templates

Templates live in `templates/` (repo-wide contribution blueprints) and `stacks/<stack>/templates/` (blueprints for documents created inside projects or stacks).

1. Start from [`templates/TEMPLATE-template.md`](templates/TEMPLATE-template.md).
2. Name template files `TEMPLATE-<kebab-name>.md`.
3. Include an HTML or blockquote header explaining:
   - **Use for:** when an author or agent should copy this template.
   - **Destination:** where the resulting document goes in a target project (or in this repo).
   - **Example:** link to a filled example if one exists under `examples/` or in the stack.
4. Put placeholder guidance inside `<!-- ... -->` comments and `<placeholder>` tokens so authors know what to replace and delete.
5. Register the template in the folder's `templates/README.md` (and in [`templates/README.md`](templates/README.md) if repo-wide).

## 4. How to write and maintain skills

Skills are portable, self-contained instruction packs that AI agents load on demand to perform repeatable workflows.

1. Read [`skills/HOW_TO_WRITE_SKILLS.md`](skills/HOW_TO_WRITE_SKILLS.md) in full before writing a skill.
2. Copy [`skills/_template/`](skills/_template/SKILL.md) to `skills/<kebab-skill-name>/`.
3. Every `SKILL.md` requires YAML frontmatter with:
   - `name`: lowercase kebab-case matching the directory name.
   - `description`: crisp statement of what the skill does **and** exact trigger conditions (when an agent should load it).
4. Keep `SKILL.md` focused and procedural (inputs, invariants, numbered steps, verification gates, output contract). Move bulky checklists or schemas into `references/` inside the skill folder.
5. Register the skill in [`skills/README.md`](skills/README.md).

## 5. When and how to update documents

Update documents in this repository whenever:

| Trigger | Action |
|---|---|
| A Product Factory job produces a `Shared` knowledge candidate | Verify the pattern is generic, place it in the owning stack or `shared/` page, cite/check upstream official docs if library behavior changed, and remove any project-specific names |
| A tool, framework, or language version changes across projects | Update the stack's `library-stack`, `tools`, or `build` chapter and record the version bump |
| A scaffold stack (`php`, `business`, `design`, etc.) gains real project experience | Move the folder `README.md` status from `Scaffold` to `Active`, populate chapters using `TEMPLATE-knowledge-doc.md`, and update [`README.md`](README.md) and [`MAP.md`](MAP.md) |
| A practice is retired or replaced | Remove or move superseded prose out of the active rule, update `**Status:**`, and note the breaking or structural change in [`CHANGELOG.md`](CHANGELOG.md) |

## 6. Verification before committing or releasing

Before committing or tagging a release of `Mat-Agh/knowledge`:

1. **Sanitization check:** Confirm zero company/product names, private hostnames, personal emails/names, or secrets appear anywhere.
2. **Relative link check:** Confirm every relative Markdown link resolves to an existing file or folder inside the repository.
3. **Index completeness:** Confirm every file is reachable from its folder `README.md`, stack `README.md`, and [`MAP.md`](MAP.md).
4. **Diagram check:** Confirm inline Mermaid blocks are valid (`pf diagrams check` if `pf` is installed).
5. **Formatting:** Run `git diff --check` to ensure no trailing whitespace or conflict markers.
6. **Release:** For released updates, add a dated entry under [`CHANGELOG.md`](CHANGELOG.md), tag `vX.Y.Z` on `main`, and publish a GitHub Release so Product Factory and managed projects pick up the new latest release link.

## Navigation

- Up: [README](README.md)
- Related: [PHILOSOPHY.md](PHILOSOPHY.md) · [AGENTS.md](AGENTS.md) · [MAP.md](MAP.md) · [Templates](templates/README.md) · [Skills](skills/README.md)
