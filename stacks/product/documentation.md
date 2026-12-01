# Product documentation

**Status:** Active
**Last updated:** 2026-11-23

## Ownership

| Domain | Owns | Never owns |
|---|---|---|
| Product | Behaviour, requirements, logical data, priorities, acceptance intent | Physical schema, wire formats, code |
| Business | Pricing, packaging, entitlement policy, go-to-market | Implementation |
| Design | Brand, design system, screen blueprints, copy | Behaviour not in a PRD or feature spec |
| Engineering repos | APIs, physical schema, implementation, technical evidence | Product scope |

Product leads behaviour. Engineering repos implement approved contracts and report
evidence back; they never redefine scope.

## Writing rules

- One home per fact. Link, do not copy. An engineering doc that needs a product
  rule links to its PRD section or feature spec.
- Every document starts with a title, `Status`, and `Last updated` (or frontmatter table).
- Active scope and history are separate. Superseded text moves to history or is
  deleted; it is not left beside the current rule.
- Decisions are ADRs (Product) or BDs (Business) with a status (`Proposed`, `Accepted`, `Superseded`).
- Open questions are named, owned and dated in `planning/OPEN_QUESTIONS.md` or `foundation/OPEN_QUESTIONS.md`; never silently assumed.
- Standard document templates are sourced from `templates/` (e.g. `TEMPLATE-prd.md`, `TEMPLATE-feature-spec.md`, `TEMPLATE-adr.md`).

## PRD and feature conventions

- **Product overview and surfaces:** `PRD-NNN-<slug>.md`, located in `product/requirements/`, using `templates/TEMPLATE-prd.md`.
- **Feature specifications:** `FEAT-XNN-<slug>.md` (`D` dashboard, `C` client, `P` platform), located in `product/features/<surface>/`, using `templates/TEMPLATE-feature-spec.md`.
- Requirements are numbered (`R1`, `R2`, …) and testable.
- Acceptance criteria name the evidence that will prove them.
- Out of scope is explicit.

## Delivery packets

A packet hands one slice of a PRD or feature to one team: the PRD sections, design frames,
data model changes, acceptance criteria and the questions engineering must answer.
Packets are versioned; a changed packet is a new version with a changelog line.

## Evidence model

A delivery-ledger row is done only when every gate is verified with durable
evidence. The gates are defined in
[evidence and done](../../shared/principles/evidence-and-done.md).

## Navigation

- Up: [Product](README.md) · [Stacks](../README.md)
