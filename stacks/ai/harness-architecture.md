# AI harness architecture

**Status:** Active
**Last updated:** 2026-12-01

Architectural pattern for black-box integration harnesses (typically Python + Docker/Compose + HTTP/WebSocket clients + MCP adapters) that validate real multi-service systems and AI workflows end to end.

## Core principles

1. **Black-box fidelity:** Test against real service containers, real databases/brokers, and published API contracts — avoid reaching into internal implementation packages.
2. **Hermetic setup & teardown:** Each test suite seeds deterministic fixtures, isolates ports/volumes/topics, and leaves zero shared state pollution.
3. **Provider abstraction:** Wrap external LLM providers, storage, or mail/push gateways behind an explicit provider interface so harnesses can run against deterministic fakes in CI or live sandboxes on demand.
4. **Contract-first assertions:** Assert HTTP status/Problem Details, event delivery, database state observable via public APIs, and exact latency/retry invariants.
5. **Machine-readable evidence:** Emit structured JUnit/JSON reports and captured failure logs so automated coordinators and reviewers can diagnose regressions without re-running manually.

## Recommended layout

```text
harness/
  src/<package>/
    config.py         # Typed env/target settings (URLs, timeouts, credentials)
    clients/          # HTTP, WebSocket, and gRPC test clients
    providers/        # Pluggable external model / webhook test doubles
    scenarios/        # Composable multi-step E2E flows
  tests/              # pytest scenario suites (smoke, contract, integration)
  pyproject.toml      # Managed with uv; crisp dev vs runtime deps
  README.md           # Exact commands to boot dependencies and run suites
```

## Separation from Product Factory state

- Generic harness patterns live in this repo (`stacks/ai/` and `stacks/python/`).
- Service-specific endpoints, fixture schemas, and environment profiles live inside the harness repository's own `docs/` directory (`docs/architecture/`, `docs/reference/`).

## Navigation

- Up: [AI stack](README.md)
- Related: [Python stack](../python/README.md) · [Test stack](../test/README.md) · [Safety and trust](safety-and-trust.md)
