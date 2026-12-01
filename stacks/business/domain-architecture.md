# Business domain architecture

**Status:** Scaffold
**Last updated:** 2026-12-01

How a repository's `business/` domain organizes commercial truth alongside `product/` and `design/`.

## Ownership boundary

- **Business owns:** market positioning, customer profiles, industry packages, licensing and entitlements policy, pricing direction, operational support/delivery assumptions, and commercial risk.
- **Business never owns:** runtime implementation, physical schemas, UI layouts, or detailed feature state machines (those belong to Engineering, Design, and Product).

## Folder layout

```text
business/
├── README.md        Domain router and reading order
├── AGENTS.md        Domain-specific agent rules
├── foundation/      BUSINESS_DEFINITION, BUSINESS_MODEL, GLOSSARY, OPEN_QUESTIONS
├── market/          Customer profiles and target industries
├── offering/        Packages, licensing, and entitlements
├── operations/      Sales-to-support journey, metrics, commercial risks
├── decisions/       BD-NNN records and business BACKLOG.md
├── meetings/        Dated meeting notes
└── lab/             Exploratory commercial research and ideas (never binding)
```

## Decisions and hypotheses

- Material commercial choices are recorded as `BD-NNN-<slug>.md` under `business/decisions/`.
- Unvalidated market beliefs must be explicitly labeled `**Hypothesis:**` until backed by evidence.
- Undecided commercial questions live in `business/foundation/OPEN_QUESTIONS.md` with an owner and date.

## Navigation

- Up: [Business stack](README.md)
- Related: [Product repository architecture](../product/repository-architecture.md) · [Templates](templates/README.md)
