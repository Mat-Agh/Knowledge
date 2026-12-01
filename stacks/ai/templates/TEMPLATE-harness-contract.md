# Harness contract: <Target System or Scenario Suite>

**Status:** Draft
**Last updated:** YYYY-MM-DD

## Scope and boundaries

- **Systems under test:** `<service A, client B, message broker>`
- **Excluded / mocked:** `<external gateway test double>`

## Prerequisites

- Required containers / services and environment variables (names only, never values).

## Scenario matrix

| ID | Scenario | Trigger / Input | Expected observable outcome |
|---|---|---|---|
| `H-01` | Happy-path flow | Valid request / event | HTTP 2xx + persisted state + downstream event |
| `H-02` | Failure / retry path | Invalid payload / transient timeout | RFC 9457 error / bounded retry without duplicates |

## Running locally and in CI

```bash
uv sync --frozen
uv run pytest -q
```

## Failure diagnostics

- Where logs, traces, and container stderr are collected on test failure.
