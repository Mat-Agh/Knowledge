# Product repository architecture

**Status:** Active
**Last updated:** 2026-12-01

Standard directory layout, three temporal horizons, shared domain skeleton, and file naming/ID conventions for product specification repositories.

## Top-level structure

```text
Product-Repo/
├── README.md               Front door: mission, reading order
├── MAP.md                  Question-to-document router for people and agents
├── CHANGELOG.md            Release history of the repository
├── REPOSITORY_STRUCTURE.md Family of repositories and contract direction
├── AGENTS.md / CLAUDE.md   Rules for AI agents (identical intent)
├── business/               Business domain (commercial truth)
├── product/                Product domain (functional truth)
├── design/                 Design domain (visual & experiential truth)
└── tools/                  Optional repository verification and export tooling
```

Universal writing guides, templates, and engineering standards live in `Mat-Agh/knowledge` (linked from `README.md` / `AGENTS.md`) rather than being copied inside every product repo.

## The three temporal horizons

Every domain separates three kinds of knowledge so teams never confuse approved behavior with upcoming plans or speculative ideas:

```mermaid
flowchart LR
  L["lab/<br/>FUTURE<br/>research, ideas, prototypes"] -- "promoted by decision" --> P["planning/<br/>NEXT<br/>roadmap, backlog, sprints"]
  P -- "approved in sprint" --> S["Specification folders<br/>NOW<br/>binding contracts"]
  S -- "retired or replaced" --> H["Git history"]
```

| Horizon | Question answered | Location | Binding? |
|---|---|---|---|
| **Now** | What is the product? What must software do and look like? | Specification folders (`foundation/`, `model/`, `requirements/`, `features/`, `catalog/`, `scenarios/`, `architecture/`, `data/`) | Yes, when `Approved` |
| **Next** | What is coming in upcoming sprints? What is still undecided? | `planning/` (roadmap, backlog, sprints, open questions) | No — a plan, not a contract |
| **Future** | What might we explore one day? | `lab/` (research, ideas, prototypes, concepts) | Never |

## Shared domain skeleton

Each domain (`product/`, `business/`, `design/`) follows the same structural skeleton (`planning/` typically lives in `product/` as the master sprint horizon):

```text
<domain>/
├── README.md        Router: purpose, reading order, folder index
├── AGENTS.md        Domain-specific agent rules
├── foundation/      Vision or definition, principles, glossary, personas
├── decisions/       Decision records (ADR-NNN or BD-NNN)
├── planning/        NEXT: roadmap, backlog, sprints, open questions
├── meetings/        Dated meeting notes
└── lab/             FUTURE: research, ideas, prototypes, concepts
```

## File naming and IDs

| Type | Folder | Filename | ID |
|---|---|---|---|
| Folder index | every folder | `README.md` | — |
| Product requirements | `product/requirements/` | `PRD-NNN-<slug>.md` | `PRD-001` |
| Feature specification | `product/features/<surface>/` | `FEAT-XNN-<slug>.md` | `FEAT-C01` |
| Critical scenario | `product/scenarios/` | `SCN-NNN-<slug>.md` | `SCN-001` |
| Provider definition | `product/catalog/providers/` | `PRV-<slug>.md` | `PRV-github` |
| Data entity | `product/data/schema/` | `<table>.md` | table name |
| Product decision | `product/decisions/` | `ADR-NNN-<slug>.md` | `ADR-001` |
| Business decision | `business/decisions/` | `BD-NNN-<slug>.md` | `BD-001` |
| Sprint plan / review | `<domain>/planning/sprints/` | `SPRINT-YYYY-NN-plan.md` / `-review.md` | `SPRINT-2026-01` |
| Meeting notes | `<domain>/meetings/` | `YYYY-MM-DD-<slug>.md` | date |
| Research note | `<domain>/lab/research/` | `RES-NNN-<slug>.md` | `RES-001` |
| Idea | `<domain>/lab/ideas/` | `IDEA-NNN-<slug>.md` | `IDEA-001` |

Rules:
- Use lowercase hyphenated slugs.
- Never reuse retired or deleted IDs.
- Keep capitalized names (`VISION.md`, `BACKLOG.md`, `GLOSSARY.md`) for singleton documents.

## Navigation

- Up: [Product](README.md)
- Related: [Document lifecycle](document-lifecycle.md) · [Templates](templates/README.md) · [Business domain](../business/domain-architecture.md) · [Design domain](../design/domain-architecture.md)
