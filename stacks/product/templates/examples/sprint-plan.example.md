> **Example only.** Illustrates [TEMPLATE-sprint-plan](../TEMPLATE-sprint-plan.md). Names, dates and items are illustrative.

# SPRINT-2026-01 — Plan

| Domain | Starts from release | Length | Start | End |
|---|---|---|---|---|
| Product | v1.0.0 | 2 weeks | 2026-11-02 | 2026-11-13 |

## Sprint goal

Approve the organization model and the role and permission rules so the data
structure work can start.

## Capacity

| Person | Role | Days available |
|---|---|---|
| Contributor A | Writer, reviewer | 8 |
| Contributor B | Writer | 10 |
| Back-End developer | Reviewer for buildability | 2 |

## Committed items

| Backlog ID | Item | Documents | Owner | Size |
|---|---|---|---|---|
| B-001 | The organization model is approved | `model/ORGANIZATION_MODEL.md` | Contributor B | M |
| B-002 | Roles and permissions are approved | `architecture/ROLES_AND_PERMISSIONS.md` | Contributor A | M |
| B-005 | Open questions Q-037 to Q-041 are decided | `planning/OPEN_QUESTIONS.md`, ADRs | Contributor A | S |

## Stretch items

- B-007 — First ERD draft exists (`architecture/diagrams/`), Contributor B, M

## Risks and dependencies

- Q-037 (moving groups) needs the final decision-maker's answer by day 3.
