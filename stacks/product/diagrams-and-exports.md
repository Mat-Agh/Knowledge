# Diagrams and exports

**Status:** Active
**Last updated:** 2026-12-01

How visual diagrams, schemas, and tool exports are authored and kept in sync inside product repositories.

## Format selection

| Need | Format | Why |
|---|---|---|
| Flows, sequences, state machines, small ERDs | Inline **Mermaid** in Markdown | Renders in GitHub/GitLab/IDEs, diffable, AI-readable |
| Large architecture or topology diagrams | **draw.io** (`.drawio`) + exported `.svg` | Editable source alongside viewable asset |
| Logical data schema & large ERDs | **DBML** (`.dbml`) + exported `.svg`/`.png` | Machine-checkable schema source |
| SQL DDL exports | Generated `.sql` in `data/exports/` | Derived from agreed schema |
| Visual screens and UI flows | **Figma** links + exported frames | Design tool remains visual source |

## Source and export travel together

Every exported binary/image committed to a repo must include:
1. Its editable **source** alongside it (or a canonical Figma URL);
2. A folder `README.md` listing each file, what it shows, source, exporting tool, and export date.

When a source changes, re-export in the same commit. Delete stale exports.

## Mermaid rules

- Prefer `flowchart`, `sequenceDiagram`, `stateDiagram-v2`, and `erDiagram`.
- Use canonical glossary names; keep diagrams compact (~15 nodes max; split large diagrams).
- Quote labels with punctuation: `A["Run (activity)"]`.
- Avoid hardcoded colors/themes so light and dark themes render cleanly.

## Size and safety

- Keep committed binary assets small (under ~5 MB); store large media externally and link.
- Never commit real customer data, secrets, or screenshots from production systems.

## Navigation

- Up: [Product](README.md)
- Related: [Writing guide](writing-guide.md) · [Documentation principles](../../shared/principles/documentation.md)
