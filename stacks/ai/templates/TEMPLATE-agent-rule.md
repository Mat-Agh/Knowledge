# <Rule Title>

**Applies to:** `<glob pattern, e.g. src/**/*.kt or **/*>`
**Scope:** `<project-only | stack-wide>`

## Hard invariants

- Keep rules short, testable, and non-overlapping with other rule files.
- State exact commands, boundaries, and forbidden patterns clearly.

## Required checks before handoff

1. `<build / typecheck command>`
2. `<unit / integration test command>`

## References

- Project docs: `docs/README.md`
- External stack handbook: `https://github.com/Mat-Agh/knowledge/releases/latest`
