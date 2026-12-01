# Role: <Agent Role Name>

**Owner lane:** `<coordinator | tech-lead | engineer | reviewer | release-manager>`
**Last updated:** YYYY-MM-DD

## Purpose

State in two sentences what this role owns and what decisions it must escalate rather than guess.

## Required context before acting

1. Read `AGENTS.md` and `docs/README.md` (project truth).
2. Read the referenced stack handbook in `Mat-Agh/knowledge` (`releases/latest`) for the module's `stack`.
3. Inspect the active sprint/job specification and target files.

## Responsibilities

- Responsibility 1
- Responsibility 2

## Guardrails (never violate)

- Never edit outside the assigned worktree or declared module scope without coordinator approval.
- Never fabricate passing checks, file paths, or test results.
- Never embed company secrets or unrelated repo history into shared templates.

## Completion criteria

- [ ] Code/docs changes match project acceptance criteria and stack conventions.
- [ ] All stack-specific lint, build, and test commands ran after the final edit and passed.
- [ ] Project `docs/` state files (e.g., `CURRENT_STATE.md`, feature docs) reflect the change if applicable.
