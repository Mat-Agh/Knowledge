# Knowledge philosophy and structure

**Status:** Active
**Last updated:** 2026-12-01

This document explains **why** this repository exists, **how** knowledge is divided between this repository and product repositories, and the principles behind every folder and rule.

## 1. Universal craft vs. project truth

Software organizations waste enormous effort — and confuse AI agents — when every repository carries stale, diverging copies of the same language handbooks, security policies, and CI templates.

We enforce a strict boundary:

| Lives in `Mat-Agh/knowledge` (here) | Lives in each product/service repository |
|---|---|
| Language idioms and architecture patterns (Kotlin, JavaScript, Python, Rust, PHP) | `CURRENT_STATE.md` and `docs/history/DEVELOPMENT_LOG.md` |
| Product, business, design, test, and AI process guides | Product PRDs, feature specs, data schemas, and approved ADRs |
| Reusable document templates and AI skills | Repository architecture, module maps, API/OpenAPI specs, symbol inventories |
| Cross-cutting API, security, CI/CD, and engineering principles | Real repo commands (`AGENTS.md`), environment setup, living canonical code files |

**Rule of thumb:** If a rule applies to *any* project built with that stack, it belongs here. If it names a specific product, service, endpoint, table, or host, it belongs in that project's repository.

## 2. Why releases are the consumption contract

Repositories managed by Product Factory reference a **release** of `Mat-Agh/knowledge` (via the latest release link and tag URL) rather than copying files into `docs/knowledge/`.

- Updates to stack standards happen in **one place**, are reviewed once, and ship as a semantic version tag (`vX.Y.Z`).
- Product repositories stay focused, small, and clean: every Markdown file inside a product repo describes *that* product and its live development state.
- When Product Factory installs into a repo or updates its documentation links, it updates the reference to the latest release of `knowledge` and points directly to the folders matching that repo's stack(s).

## 3. Folder philosophy

```text
knowledge/
├── README.md           Front door and navigation
├── PHILOSOPHY.md       Why the structure exists (this file)
├── CONTRIBUTING.md     How humans and agents write/update docs, templates, and skills
├── AGENTS.md           Mandatory instructions for AI agents working in this repo
├── CLAUDE.md           Loads @AGENTS.md
├── MAP.md              Question → document and stack → folder router
├── CHANGELOG.md        Release history
├── templates/          Meta-templates for contributing to this repository
├── skills/             Reusable AI skills + skill authoring guide
├── shared/             Cross-cutting foundations (principles, api, security, cicd)
└── stacks/             One folder per stack (product, business, design, test,
                        kotlin, php, javascript, python, rust, ai)
```

### Why `shared/` vs. `stacks/`

- **`shared/`** holds practices that cut across every language and product surface: general engineering invariants, HTTP/event contract conventions, security classification and threat modeling, and CI/CD & GitFlow rules.
- **`stacks/<stack>/`** holds knowledge specific to one discipline or technology stack:
  - Craft/discipline stacks: `product`, `business`, `design`, `test`, `ai`
  - Language/runtime stacks: `kotlin`, `php`, `javascript`, `python`, `rust`
- Each stack owns its own `README.md`, optional sub-targets (such as `stacks/kotlin/client/` and `stacks/kotlin/backend/spring/`, or `stacks/javascript/web/`), and a local `templates/` folder for stack-specific blueprints.

### The three temporal horizons (for product/business/design docs)

For product-oriented repositories, `stacks/product/` codifies the **three horizons** model so teams and agents never confuse speculation with approved contracts:

```mermaid
flowchart LR
  L["lab/<br/>FUTURE<br/>research, ideas, prototypes"] -- "promoted by decision" --> P["planning/<br/>NEXT<br/>roadmap, backlog, sprints"]
  P -- "approved for delivery" --> S["Specification folders<br/>NOW<br/>binding contracts"]
  S -- "replaced or retired" --> H["Git history"]
```

## 4. Only earned knowledge

Never write speculative guides for tools or frameworks we have not used and verified.

- **Active stacks** (`product`, `kotlin`, `javascript`, `python`, `rust`, `ai`, `test`, `shared`) hold verified patterns distilled from real deliveries.
- **Scaffold stacks** (`php`, `business`, `design`, and unfilled sub-areas like `stacks/javascript/node/`) provide clean directory skeletons, `README.md` indexes, `CONTRIBUTING.md` checklists, and starter templates so contributors know *exactly* where to add earned knowledge later without inventing ad-hoc layouts.

## 5. Dual readership: humans and AI agents

Every document in this repository is read both by engineers skimming for an answer and by AI agents taking instructions literally:

1. **Index before content:** `MAP.md` → `stacks/<stack>/README.md` → target document. An agent should reach any answer in at most three hops without scanning the whole repo.
2. **One home per fact:** Link to the owning page; never duplicate paragraphs across stacks.
3. **Explicit negatives and boundaries:** State what must *not* happen (for example, "controllers must not contain business rules") instead of leaving prohibitions implied.
4. **Generic and public-safe:** This repository is public. Never include company-internal names, private product names, internal URLs, credentials, or personal data.

## Navigation

- Up: [README](README.md)
- Next: [Contributing guide](CONTRIBUTING.md) · [AGENTS.md](AGENTS.md) · [MAP.md](MAP.md)
