# Requirements and delivery

**Status:** Active
**Last updated:** 2026-11-23

## From idea to merged change

1. An idea in `lab/` or backlog is promoted by a decision into `planning/`.
2. A PRD (`product/requirements/`) and feature specs (`product/features/`) are drafted and approved for sprint delivery.
3. Product writes delivery packets per receiving team: backend, client, web, design.
4. Engineering answers open questions, then implements on job branches, one repo per change.
5. Evidence flows back into the acceptance ledger and delivery status updates to `Delivered`.
6. Humans merge, tag and release.

## PRDs and features

- **Requirements PRDs:** `PRD-NNN-<slug>.md`, one overview and one per surface. Defines goals, user personas, scope, and links to features.
- **Feature specifications:** `FEAT-XNN-<slug>.md`, one capability each with numbered, testable requirements (`R1`, `R2`, …) and testable acceptance criteria.
- Acceptance criteria name the evidence that will prove them.
- Out of scope, design frames, data touched, and open questions are explicit.

## Packets

A packet hands one slice of a PRD or feature to one team: the requirements, design frames,
data model changes, acceptance criteria, and questions engineering must answer.
Packets are versioned; a changed packet is a new version with a changelog line.

## Ledgers and horizons

- **Specification folders (NOW):** Approved product contracts, tracked by delivery status (`Approved` vs `Delivered`).
- **Planning horizon (NEXT):** Roadmaps, backlog, open questions, and sprint plans/reviews.
- **Delivery ledger:** One row per requirement × gate, with evidence links.
- **Feature matrix:** Capabilities × surfaces × status (`planned`, `in progress`, `implemented`, `verified`).
- **Current confirmed state:** One page saying what is confirmed in stage or production today, with evidence.

## Product-first vs code-first

During research and development, confirmed code may update product docs. Once a
product says product-first is in force (record it as an ADR), product, design and
acceptance docs change first and implementation follows. Do not assume either; read
the product's governance.

## Navigation

- Up: [Product](README.md) · [Stacks](../README.md)
