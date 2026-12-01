# Map maintenance

**Status:** Active
**Last updated:** 2026-12-01

A specification repository is navigable in **at most three hops** (`MAP.md` → domain `README.md` → folder `README.md` → document) only if every change updates its indexes.

## Index hierarchy

```mermaid
flowchart TD
  M["MAP.md<br/>question → document"] --> R["Domain README.md<br/>reading order + folders"]
  R --> F["Folder README.md<br/>files, status, next ID"]
  F --> D["Document<br/>Related cross-links"]
```

## Folder README contract

Every folder maintains a `README.md` (using `TEMPLATE-folder-readme.md`) containing:
1. **Purpose** — what belongs here and what does not.
2. **Contents** — table of every file and subfolder with status and one-line summary.
3. **Next free ID** — for numbered document series (`PRD-NNN`, `FEAT-XNN`, `ADR-NNN`, `BD-NNN`, `SCN-NNN`).
4. **Up and across** — links to parent and related folders.

## Generated views & companion translations

- If the repository builds generated atlas pages (such as `ATLAS.html` or `DATA_ATLAS.html`) or ERD exports, regenerate and verify them in CI alongside Markdown changes.
- If the repository keeps bilingual companions (for example `<doc>.fa.md`), keep the canonical English `.md` as the primary link target in `MAP.md` and `README.md` indexes, update both language files in the same commit, and keep glossary/code identifiers in English.

## Change checklist

- [ ] Document started from its template; metadata table filled; template comments deleted
- [ ] Added/renamed/moved/deleted files updated in folder `README.md`
- [ ] `MAP.md` and domain `README.md` updated when folders or entry docs change
- [ ] Atlases, data schemas, and exports regenerated if decided facts or models changed
- [ ] All relative links and `#anchors` resolve
- [ ] No duplicated facts (link to owning document instead)
- [ ] New domain terms added to `GLOSSARY.md`
- [ ] `git diff --check` passes

## Navigation

- Up: [Product](README.md)
- Related: [Repository architecture](repository-architecture.md) · [Working with AI](working-with-ai.md)
