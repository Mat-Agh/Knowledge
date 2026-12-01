# Working with AI on product specifications

**Status:** Active
**Last updated:** 2026-12-01

AI agents accelerate drafting, consistency audits, translation, and index checks, while humans retain all product decisions and document approvals.

## High-value uses

| Task | Example prompt |
|---|---|
| Draft from template | "Draft `FEAT-C08` from `TEMPLATE-feature-spec.md` using these meeting notes; list every gap as an open question." |
| Cross-check consistency | "Compare `FEAT-C02` against `ROLES_AND_PERMISSIONS.md` and list contradictions." |
| Check indexes and links | "Run the map-maintenance checklist for this branch." |
| Summarize a meeting | "Turn these notes into a meeting record and list the owning docs that must change." |
| Find scenario gaps | "Which states in `LIFECYCLES.md` lack a failure scenario under `scenarios/`?" |

## Non-negotiable rules

1. **Give the agent the map, not the whole repo.** Direct agents to `MAP.md` and the relevant domain/folder `README.md`.
2. **Never invent requirements.** Unknowns must be surfaced as explicit `Open question` items quoting existing sources, never silently filled in.
3. **Human review before `In review`; human commit for `Approved`.** AI agents only draft (`Draft`); humans verify and approve.
4. **No secrets or customer PII in prompts.**
5. **Respect repo attribution rules.** Follow the project's git identity and attribution policy (`vcs.attribution`).
6. **AI prototypes stay in `lab/`.** Exploratory mocks never override approved specifications.

## Review checklist for AI-drafted specs

- [ ] Terms match `GLOSSARY.md` exactly
- [ ] Consistent with `model/` and accepted `decisions/`
- [ ] No invented facts — all gaps listed as open questions
- [ ] Links resolve to owning docs; no copied rules
- [ ] Acceptance criteria are testable (`Given / When / Then`)

## Navigation

- Up: [Product](README.md)
- Related: [Writing guide](writing-guide.md) · [Document lifecycle](document-lifecycle.md) · [AI stack](../ai/README.md)
