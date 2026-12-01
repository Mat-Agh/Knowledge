---
name: project-docs-sync
description: Keep a product or service repository's project-specific documentation updated without copying generic stack handbooks, and ensure it links properly to the latest Mat-Agh/knowledge release.
---

# Project Docs Sync

Maintain clean separation between project-specific truth in a product repository and universal stack knowledge in `Mat-Agh/knowledge`.

## When to use

- Updating documentation during or after feature implementation, refactors, or dependency updates in a Product Factory-managed repo
- Migrating a repository off legacy copied `docs/knowledge/` handbooks onto `Mat-Agh/knowledge` release links

## When NOT to use

- Authoring generic stack standards or templates that belong in `Mat-Agh/knowledge` itself (use `knowledge-author` instead)

## Hard rules

- Never copy generic stack chapters from `Mat-Agh/knowledge` into `docs/knowledge/` inside a product repository.
- Keep only project-specific docs in the product repo (`CURRENT_STATE.md`, `docs/history/DEVELOPMENT_LOG.md`, `docs/architecture/`, `docs/decisions/`, `docs/features/`, `docs/reference/`, `docs/api/`, `docs/data/`, `AGENTS.md`, `docs/README.md`).
- Reference `https://github.com/Mat-Agh/knowledge/releases/latest` (and the repo's mapped stack folder links) from `docs/README.md`, `AGENTS.md`, and `.factory/factory.yaml`.

## Procedure

1. **Check project descriptor & stack.** Read `.factory/factory.yaml` and `AGENTS.md` to confirm the module `stack` and `docs_root`.
2. **Synchronize external knowledge links.** Run `pf knowledge sync` (or `pf knowledge plan` first to preview) so `docs/README.md`, `AGENTS.md`, and `.factory/factory.yaml` point to the latest `Mat-Agh/knowledge` release and stack folders, and any legacy generic handbook copies are cleaned up while preserving project-specific `reference/` and setup/command docs.
3. **Update project-specific truth.** In the working branch:
   - Update `CURRENT_STATE.md` when capabilities or dependencies change.
   - Prepend an entry in `docs/history/DEVELOPMENT_LOG.md`.
   - Update `docs/features/IMPLEMENTATION_STATUS.md`, `docs/reference/symbol-inventory.md` (`pf docgen`), API contracts, and ADRs as needed.
4. **Verify.** Run `pf docs-map --docs <docs_root> --fix` (where Factory routing format applies), `pf diagrams check`, and `git diff --check`.
