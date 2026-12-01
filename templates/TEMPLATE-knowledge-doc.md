<!--
Use for: Writing a reusable knowledge chapter under stacks/<stack>/ or shared/<area>/.
Destination: stacks/<stack>/<topic>.md or shared/<area>/<topic>.md
Delete all HTML hint comments before committing.
-->

# <Chapter Title>

**Status:** Active
**Last updated:** YYYY-MM-DD

<!-- One short paragraph: what problem this chapter governs, who reads it, and what is out of scope. -->
<Summary paragraph.>

## Rules & invariants

<!-- Put the most critical, review-blocking rules first. State prohibitions explicitly ("Never ..."). -->

- <Invariant 1>
- <Invariant 2>

## Architecture / structure

<!-- Use a small table or inline Mermaid diagram (`flowchart`, `sequenceDiagram`, `stateDiagram-v2`, `erDiagram`).
     Quote labels containing punctuation: A["Service (worker)"]. -->

| Component / Layer | Responsibility | Must not |
|---|---|---|
| `<layer>` | <what it owns> | <what is forbidden here> |

## Patterns & examples

<!-- Use generic placeholders like <product>, <service>, <base-package>. Never leak private names or secrets. -->

```text
<canonical layout or snippet>
```

## Verification & gates

<!-- Exact commands or checks that verify compliance with this chapter. -->

- <Gate or check>

## Anti-patterns

- <Common mistake reviewers reject on sight>

## Navigation

- Up: [Templates](README.md)

```markdown
- Related: [<Related Doc>](<relative-path>.md)
```
