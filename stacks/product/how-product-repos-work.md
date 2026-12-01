# How product repositories work

**Status:** Active
**Last updated:** 2026-12-01

A product specification repository decides **what a product is, why it exists, who it serves, how it must behave, and how it must look**. It holds no application runtime code.

## Why Business, Product, and Design share one repository

Business decides what is sold, Product decides what the software does, and Design decides how it looks and feels. When they work in separate places, decisions drift across teams. Sharing one specification repository ensures:

- a single merge request can change an offering package (Business), the feature it unlocks (Product), and its screen contract (Design) together;
- every team reviews cross-domain changes through one process;
- one release tag captures a consistent snapshot of Business, Product, and Design truth.

| Domain folder | Team | Has final authority on |
|---|---|---|
| `business/` | Business | Market, customer segments, packages, licensing, pricing, commercial risk |
| `product/` | Product | Concepts, behavior, roles and permissions, features, scenarios, architecture needs, logical data model |
| `design/` | Design | Brand, design system, tokens, components, screens, copy, Figma links |

When two authorities disagree, record the disagreement as an open question and resolve it through a decision record — never silently overwrite another team's specification.

## The release tag as the single source of truth

Specification repositories typically maintain two long-lived branches:
- `develop` — reviewed work integrated during sprints;
- `main` — released state, updated only from `develop`.

A **release** (`vX.Y.Z` tag on `main`) is the binding source of truth for Design, Engineering, and Test teams. Work in progress on `develop` may be inspected for planning, never treated as final commitment.

Inside a release, only documents marked `Approved` are binding contracts. `Draft` and `In review` documents show direction, not commitment. Content under `lab/` is never binding.

## How downstream teams use the specification repo

| Team | Reads | Never does |
|---|---|---|
| Design | Approved concepts, features, scenarios; Business packages | Design from a `lab/` idea without a Product decision |
| Engineering | Approved features, model, scenarios, architecture needs, data model | Implement from a prototype, draft, or meeting note |
| Test / QA | Acceptance criteria in features and scenarios | Invent expected behavior the specification does not state |
| AI agents | `MAP.md`, then only the documents the map points to | Scan the whole repository to guess one requirement |

If a specification is silent or contradictory on a needed rule, do not guess: open an issue or record an entry in `planning/OPEN_QUESTIONS.md`.

## Navigation

- Up: [Product](README.md)
- Next: [Repository model](repository-model.md) · [Repository architecture](repository-architecture.md) · [Document lifecycle](document-lifecycle.md)
