# Document lifecycle

**Status:** Active
**Last updated:** 2026-12-01

Every specification document carries a metadata table under its title showing **Status** (authority) and, for features/scenarios/catalog items, **Delivery** (implementation reality).

## Document status

```mermaid
stateDiagram-v2
  [*] --> Draft
  Draft --> InReview: ready for review
  InReview --> Draft: changes requested
  InReview --> Approved: designated approver commits Approved
  Approved --> InReview: change proposed
  Approved --> Superseded: replaced by another doc
  Approved --> Retired: removed from product
```

| Status | Meaning | Who sets it |
|---|---|---|
| `Draft` | Work in progress; may be incomplete | Anyone |
| `In review` | Complete enough to review; not yet binding | Author |
| `Approved` | Final and binding from the next release | Designated human approver in a dedicated approval commit |
| `Superseded` | Replaced; names the replacement doc | Maintainer / author |
| `Retired` | Removed from the product; archived or deleted in the next release | Maintainer / author |

### Approval rule

Approval is an explicit human commit (`docs(<domain>): approve <ID> <slug>`) separate from content edits so Git history clearly shows who approved what and when. Approving a PR/MR allows merging into `develop`; it does not mark a document `Approved`. AI agents never set `Approved`.

## Delivery status

| Delivery | Meaning |
|---|---|
| `Not started` | Specified; not yet assigned to a sprint |
| `Planned` | Assigned to a named sprint |
| `In progress` | Actively being built |
| `Delivered` | Released in software and verified against acceptance criteria (names the software release tag) |
| `Changed` | Previously delivered, but specification changed and software must catch up |

Update delivery status only from verified engineering evidence, never from intent.

## Lab lifecycle

Items under `lab/` use `Exploring`, `Proposed`, `Promoted`, `Parked`, and `Dropped`. A lab item becomes binding only after a decision record (`ADR` or `BD`) accepts it, a backlog item is scheduled, and a specification is drafted from its template.

## Navigation

- Up: [Product](README.md)
- Related: [Writing guide](writing-guide.md) · [Working with AI](working-with-ai.md) · [Sprint workflow](sprint-workflow.md)
