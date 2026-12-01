# Product templates

**Status:** Active
**Last updated:** 2026-12-01

Standard templates for every document type in a three-horizon product specification repository. Copy the template to the destination column, rename it, fill every section, and delete template `<!-- ... -->` hints before review.

- Writing standards: [Writing guide](../writing-guide.md)
- Naming and folders: [Repository architecture](../repository-architecture.md)

## Structure and navigation

| Template | Creates | Destination | Example |
|---|---|---|---|
| [Folder README](TEMPLATE-folder-readme.md) | Index of a folder | `<folder>/README.md` | — |
| [Domain agent guide](TEMPLATE-domain-agents.md) | Agent rules for a team domain | `<domain>/AGENTS.md` | — |
| [Exports README](TEMPLATE-exports-readme.md) | Index of diagram sources and exports | `diagrams/`, `exports/` | [example](examples/exports-readme.example.md) |

## Product specification

| Template | Creates | Destination | Example |
|---|---|---|---|
| [PRD](TEMPLATE-prd.md) | Requirements of the product or one surface | `product/requirements/` | — |
| [Feature specification](TEMPLATE-feature-spec.md) | Behavior of one feature | `product/features/<surface>/` | — |
| [Scenario](TEMPLATE-scenario.md) | Critical scenario to monitor and handle | `product/scenarios/` | — |
| [Provider](TEMPLATE-provider.md) | One integration provider, tools, and skills | `product/catalog/providers/` | — |
| [Default workflow](TEMPLATE-default-workflow.md) | A ready-made shipped workflow | `product/catalog/DEFAULT_WORKFLOWS.md` | — |
| [Glossary entry](TEMPLATE-glossary-entry.md) | A defined domain concept | `product/foundation/GLOSSARY.md` | — |
| [Persona](TEMPLATE-persona.md) | A user or operator persona | `product/foundation/PERSONAS.md` | — |
| [Data entity](TEMPLATE-data-entity.md) | One table of the logical data model | `product/data/schema/` | [example](examples/data-entity.example.md) |

## Business & decisions

| Template | Creates | Destination | Example |
|---|---|---|---|
| [Industry package](TEMPLATE-industry-package.md) | Commercial package for an industry | `business/offering/PACKAGES.md` | — |
| [Business decision](TEMPLATE-business-decision.md) | Commercial decision record (`BD-NNN`) | `business/decisions/` | — |
| [Product decision (ADR)](TEMPLATE-adr.md) | Product or architecture decision (`ADR-NNN`) | `product/decisions/` | — |

## Planning (next horizon)

| Template | Creates | Destination | Example |
|---|---|---|---|
| [Roadmap](TEMPLATE-roadmap.md) | Milestones across tracks | `product/planning/ROADMAP.md` | — |
| [Backlog](TEMPLATE-backlog.md) | Prioritized work items | `product/planning/BACKLOG.md`, `business/decisions/BACKLOG.md` | — |
| [Open questions](TEMPLATE-open-questions.md) | Unresolved questions with owners | `product/planning/OPEN_QUESTIONS.md`, `business/foundation/OPEN_QUESTIONS.md` | — |
| [Sprint plan](TEMPLATE-sprint-plan.md) | Sprint kickoff plan | `product/planning/sprints/` | [example](examples/sprint-plan.example.md) |
| [Sprint review](TEMPLATE-sprint-review.md) | Sprint review & retrospective | `product/planning/sprints/` | [example](examples/sprint-review.example.md) |
| [CHANGELOG entry](TEMPLATE-changelog-entry.md) | Release changelog notes | `CHANGELOG.md` | — |

## Meetings and lab (future horizon)

| Template | Creates | Destination | Example |
|---|---|---|---|
| [Meeting notes](TEMPLATE-meeting-notes.md) | Record of a meeting and linked decisions | `<domain>/meetings/` | — |
| [Research note](TEMPLATE-research-note.md) | Exploratory investigation (`RES-NNN`) | `<domain>/lab/research/` | — |
| [Idea](TEMPLATE-idea.md) | Non-binding future idea (`IDEA-NNN`) | `<domain>/lab/ideas/` | — |
| [Prototype / concept](TEMPLATE-prototype.md) | Prototype or concept folder README | `<domain>/lab/prototypes/<name>/`, `<domain>/lab/concepts/<name>/` | [example](examples/prototype-readme.example.md) |

## Examples

[`examples/`](examples/README.md) holds filled reference examples. They are illustrative and never binding.

## Navigation

- Up: [Product stack](../README.md) · [Global templates](../../../templates/README.md)
