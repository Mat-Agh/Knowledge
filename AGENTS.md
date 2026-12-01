# Agent instructions — Knowledge

Read this file before reading, authoring, or updating anything in this repository.

## Reading order

1. [PHILOSOPHY.md](PHILOSOPHY.md) — understand the boundary between universal knowledge (here) and project-specific truth (in product repos).
2. [CONTRIBUTING.md](CONTRIBUTING.md) — rules for writing knowledge docs, templates, and skills, and keeping indexes synchronized.
3. [MAP.md](MAP.md) — find the exact stack or shared folder for your task instead of scanning the entire tree.
4. Open only the target stack's `README.md` and the specific chapter(s) needed.

## Hard rules for AI agents

- **Keep everything generic and public-safe.** This repository is public. Never write private product names, company names, internal hostnames, private repo URLs, credentials, tokens, or personal names. Use placeholders such as `<product>`, `<service>`, `<base-package>`, and `<port>`.
- **Only earned knowledge.** Never invent frameworks, best practices, or tool flags for scaffold stacks (`php`, `business`, `design`, or unfilled sub-areas) unless verified against real projects or authoritative primary sources.
- **Use the templates.** Always start new documents from [`templates/`](templates/README.md), new stack docs from `<stack>/templates/` if present, and new skills from [`skills/_template/SKILL.md`](skills/_template/SKILL.md). Remove template hint comments before finishing.
- **Maintain the map in the same change.** Whenever you add, rename, move, or delete a file, update the folder `README.md`, the stack `README.md` (if structural), and [`MAP.md`](MAP.md).
- **One home per fact.** Put cross-cutting rules in `shared/`, stack rules in `stacks/<stack>/`, and link between them using relative Markdown paths.
- **Verify before finishing.** Check every relative link resolves, inspect inline Mermaid blocks (`pf diagrams check` if available), and run `git diff --check`.
- **Humans own releases.** Never tag or publish releases unless explicitly authorized by the maintainer.

## Product Factory integration

[Product Factory](https://github.com/Mat-Agh/product-factory) maps project `stack` identifiers to folders in this repository (see [`MAP.md`](MAP.md#product-factory-stack-mapping)). When changing folder names under `stacks/` or `shared/`, check whether Product Factory's stack map needs a matching update.
