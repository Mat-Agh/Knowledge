# Multi-repository product model

**Status:** Active
**Last updated:** 2026-11-23

A product split across repositories keeps one authority per domain and a clear
contract direction.

| Repository | Owns | Must not redefine |
|---|---|---|
| Product (`business`, `product`, `design`, `development`, `templates`) | Commercial truth, requirements, logical data, roadmap, brand, tokens, screens, copy, doc templates | Runtime API or schema details, implementation status |
| Web front-end | Browser applications, shared JS/TS packages, web delivery images | Product policy, backend persistence, client implementation |
| Backend services | APIs, physical schema, auth and security, realtime, providers, operations, installer | Product scope, commercial policy, client visual behaviour |
| Mobile client | The app, shared multiplatform logic, local state, platform adapters | Product policy, physical backend schema |
| Vendor control plane (if any) | Vendor-operated services that are never shipped to customers | Customer installers and customer data |

## Contract direction

```mermaid
flowchart TD
  Business["Business policy"] --> Product["Product contract"]
  Design["Design contract"] --> Product
  Product --> Web["Web applications"]
  Product --> Backend["Backend services"]
  Product --> Client["Mobile client"]
  Product --> Evidence["Cross-repository acceptance evidence"]
```

Product requirements win when behaviour is ambiguous. The backend owns physical
persistence and API detail; clients own their implementations.

## Product repository architecture

The product repository is structured into distinct top-level domains, separating
the three temporal horizons of knowledge, and using standard domain skeletons and templates.

### Top-level structure

```text
Product-Repo/
├── README.md               Front door: product mission, reading order
├── MAP.md                  Question-to-document router for people and agents
├── CHANGELOG.md            Version history and releases of the repository
├── REPOSITORY_STRUCTURE.md The family of product repositories and how they relate
├── AGENTS.md / CLAUDE.md   Rules for AI agents (identical intent)
├── business/               Business team domain (commercial truth)
├── product/                Product team domain (functional truth)
├── design/                 Design team domain (visual and experiential truth)
├── development/            Engineering handbook, workflows, guidelines and knowledge
├── templates/              Document templates (TEMPLATE-*.md) and examples
└── tools/                  Repository verification and generation tooling
```

### The three horizons

Every domain separates three kinds of knowledge:

```mermaid
flowchart LR
  L["lab/<br/>FUTURE<br/>research, ideas, prototypes"]
  P["planning/<br/>NEXT<br/>roadmap, backlog, sprints"]
  S["Specification folders<br/>NOW<br/>approved product"]
  L --> P
  P --> S
  S --> X["Superseded<br/>(Git history)"]
```

| Horizon | Question it answers | Where | Binding? |
|---|---|---|---|
| **Now** | What is the product? What must software look like and do? | Specification folders (`foundation/`, `model/`, `requirements/`, `features/`, `catalog/`, `scenarios/`, `architecture/`, `data/`) | Yes, when `Approved` |
| **Next** | What are we doing in coming sprints? What is still undecided? | `planning/` (roadmap, backlog, sprints, open questions) | No — a plan, not a contract |
| **Future** | What might we do one day? What are we exploring? | `lab/` (research, ideas, prototypes, concepts) | Never |

### Shared domain skeleton

`business/` and `product/` use the same skeleton, with one difference: `planning/`
exists in `product/` as the master product planning horizon.

```text
<domain>/
├── README.md        Router: purpose, reading order, folder index
├── AGENTS.md        Agent rules specific to the domain
├── foundation/      Identity: vision or definition, principles, vocabulary
├── decisions/       Decision records (why something is the way it is)
├── planning/        NEXT (Product only): roadmap, backlog, sprints, open questions
├── meetings/        Notes of meetings that matter
└── lab/             FUTURE: research, ideas, prototypes, concepts
```

### Product domain folders

- `atlas/`: ATLAS.md (the one-page picture of everything decided and delivered in English and local languages).
- `foundation/`: VISION, PRINCIPLES, GLOSSARY, PERSONAS, PRODUCT_MAP, BLUEPRINT, PRD.
- `model/`: Definitions and conceptual rules (entities, relations, lifecycles).
- `requirements/`: High-level PRDs (`PRD-NNN-<slug>.md`): overview and per-surface requirements.
- `features/`: Detailed feature specifications (`FEAT-XNN-<slug>.md`) grouped by surface.
- `catalog/`: Providers (`catalog/providers/PRV-<slug>.md`), MCP tools, skills, default workflows.
- `scenarios/`: Critical edge and failure scenarios (`SCN-NNN-<slug>.md`).
- `architecture/`: System context, harness requirements, deployment, roles and permissions, diagrams and ERD.
- `data/`: Data atlas (`atlas/`), DBML schema (`<product>.dbml`), entity specifications (`schema/<table>.md`), tool exports (`exports/`).
- `decisions/`: Product Architecture Decision Records (`ADR-NNN-<slug>.md`).
- `planning/`: Roadmap, backlog, open questions, and sprint plans/reviews.
- `meetings/`: Meeting notes (`YYYY-MM-DD-<slug>.md`).
- `lab/`: Future research (`RES-NNN`), ideas (`IDEA-NNN`), prototypes, and concepts.

### Business domain folders

- `foundation/`: BUSINESS_DEFINITION, BUSINESS_MODEL, GLOSSARY, OPEN_QUESTIONS.
- `market/`: CUSTOMER_PROFILES, INDUSTRIES.
- `offering/`: PACKAGES, LICENSING_AND_ENTITLEMENTS.
- `operations/`: DELIVERY_AND_SUPPORT, METRICS, RISKS.
- `decisions/`: Business decisions (`BD-NNN-<slug>.md`) and business backlog.
- `meetings/`, `lab/`: Shared skeleton folders.

### Design domain folders

- `brand/`: Brand identity, logo assets, guidelines.
- `design-language/`: Design tokens, typography, colors, theme contracts.
- `components/`: Component dictionary, atomic design specifications.
- `screens/`: Screen blueprints and states references.
- `figma/`: Page plans and design file exports.
- `i18n/`: Localized copy strings.

### Document templates and naming conventions

Document types follow strict ID and filename formats:

| Type | Folder | Filename | ID |
|---|---|---|---|
| Product requirements | `product/requirements/` | `PRD-NNN-<slug>.md` | `PRD-001` |
| Feature specification | `product/features/<surface>/` | `FEAT-XNN-<slug>.md` | `FEAT-C01` |
| Critical scenario | `product/scenarios/` | `SCN-NNN-<slug>.md` | `SCN-001` |
| Provider definition | `product/catalog/providers/` | `PRV-<slug>.md` | `PRV-internal` |
| Data entity | `product/data/schema/` | `<table>.md` | Table name |
| Product decision | `product/decisions/` | `ADR-NNN-<slug>.md` | `ADR-001` |
| Business decision | `business/decisions/` | `BD-NNN-<slug>.md` | `BD-001` |
| Sprint plan / review | `<domain>/planning/sprints/` | `SPRINT-YYYY-NN-plan.md` | `SPRINT-2026-01` |
| Research note | `<domain>/lab/research/` | `RES-NNN-<slug>.md` | `RES-001` |
| Product idea | `<domain>/lab/ideas/` | `IDEA-NNN-<slug>.md` | `IDEA-001` |

Templates for every document type reside in `templates/` (with reference examples in `templates/examples/`).

## Synchronisation rule

A product change to entities, permissions, navigation or integration policy
updates every affected repo's handoff in the same change (through each repo's
`cross-project/` docs). Business changes to packaging or entitlement name the
product and backend capability impact. Design changes map to product UX contracts
and to each consuming design system.

## Workspace

A workspace repository that pins the children (git submodules or gitlinks) holds
no product code. Children publish first; the workspace pin moves after. Names
matter: call each repo by its agreed name (a mobile "Client" is not a "Frontend").

## Navigation

- Up: [Product](README.md) · [Stacks](../README.md)
