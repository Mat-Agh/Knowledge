# Sprint workflow (specification repos)

**Status:** Active
**Last updated:** 2026-12-01

How Product and Business work runs in release-anchored sprints inside a product specification repository.

## Release-anchored cycle

```mermaid
flowchart LR
  R["Release vX.Y.0"] --> P["Sprint plan (1–2 weeks)"]
  P --> W["Draft and review MRs into develop"]
  W --> A["Human approvals (Approved commits)"]
  A --> RV["Sprint review"]
  RV --> R2["Next release vX.Y+1.0"]
```

1. **Start from a release:** A release tag on `main` anchors the sprint baseline.
2. **Plan (`SPRINT-YYYY-NN-plan.md`):** Pull prioritized items from `product/planning/BACKLOG.md` and `business/decisions/BACKLOG.md`, assign owners, and list open questions to resolve.
3. **Author & review:** Draft documents on short-lived branches (`docs/<topic>`) and merge via PR/MR into `develop`.
4. **Approve:** Designated human approvers review completed docs and mark them `Approved` in dedicated approval commits.
5. **Review (`SPRINT-YYYY-NN-review.md`):** Record what was approved, delivered by engineering, or deferred, then tag the next release on `main`.

## Navigation

- Up: [Product](README.md)
- Related: [Document lifecycle](document-lifecycle.md) · [Requirements and delivery](requirements-and-delivery.md)
