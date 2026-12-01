---
name: knowledge-author
description: Add, extract, rewrite, update, or organize reusable development knowledge, templates, or skills in the Mat-Agh/knowledge repository. Use when promoting a shared lesson from a project, adding a new stack guide, or creating a template or skill here.
---

# Knowledge Author

Safely author, sanitize, and index reusable knowledge, templates, and skills inside `Mat-Agh/knowledge`.

## When to use

- Promoting a reusable pattern or shared knowledge candidate from a product repository into `Mat-Agh/knowledge`
- Updating a stack handbook when a framework, tool, or workflow convention evolves
- Adding a new template under `templates/` or `stacks/<stack>/templates/`
- Adding a new portable skill under `skills/`

## When NOT to use

- Recording project-specific facts (state, endpoints, DB tables, sprint plans, project ADRs) — those stay inside the owning product repository

## Prerequisites

- Read [PHILOSOPHY.md](../../PHILOSOPHY.md), [CONTRIBUTING.md](../../CONTRIBUTING.md), and [MAP.md](../../MAP.md)
- When authoring a skill, also read [HOW_TO_WRITE_SKILLS.md](../HOW_TO_WRITE_SKILLS.md)

## Hard rules

- **Public-safe & generic:** Never include private product names, company names, internal hostnames, personal emails/names, or credentials. Replace concrete project names with `<product>`, `<service>`, `<base-package>`, `<port>`.
- **Only earned knowledge:** Do not invent unverified patterns for scaffold stacks (`php`, `business`, `design`, etc.). Keep unverified areas clearly marked as scaffolds.
- **One home per fact:** Place cross-cutting rules under `shared/`, stack rules under `stacks/<stack>/`, and cross-link with relative Markdown paths.
- **Templates first:** Always derive new chapters from `templates/TEMPLATE-knowledge-doc.md` (or matching template) and delete all `<!-- ... -->` comment hints.

## Procedure

1. **Locate target.** Check [`MAP.md`](../../MAP.md) and the target stack `README.md` to confirm whether an existing file already owns the topic.
2. **Draft or update.** Copy the matching template from [`templates/`](../../templates/README.md) (or update the existing chapter), preserving clean Markdown structure, `**Status:**` and `**Last updated:**` headers, tables, and inline Mermaid blocks.
3. **Update indexes.** Update the containing folder's `README.md`, the stack `README.md` (if a file was added/moved/removed), and [`MAP.md`](../../MAP.md) (if a top-level topic changed).
4. **Verify.**
   - Scan changed files for leaked company/product names, private URLs, or secrets.
   - Verify all relative Markdown links resolve to existing files or folders.
   - Lint Mermaid blocks (`pf diagrams check` if available) and run `git diff --check`.
5. **Release readiness (when shipping a version).** Update `CHANGELOG.md` and coordinate with the maintainer to tag `vX.Y.Z` and publish a GitHub Release.

## Output contract

- Exact list of created/updated knowledge files, templates, or skills
- Confirmation that folder indexes, `MAP.md`, relative links, and sanitization checks passed
