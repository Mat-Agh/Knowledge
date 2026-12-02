# AI harness architecture

**Status:** Active
**Last updated:** 2026-12-01

Architectural pattern for black-box integration harnesses (typically Python + Docker/Compose + HTTP/WebSocket clients + MCP adapters) that validate real multi-service systems and AI workflows end to end.

## Core principles

1. **Black-box fidelity:** Test against real service containers, real databases/brokers, and published API contracts — avoid reaching into internal implementation packages.
2. **Reasoner-only execution boundary (production harnesses):** When running an AI reasoning sidecar (e.g., FastAPI + agent runtime), the harness **only reasons** and emits validated structured JSON outputs (`proposal`, `workflow`, `read`, `question`, `not_understood`). The calling service retains RBAC enforcement, approval gates, secret injection, and actual tool/MCP execution.
3. **Untrusted-data isolation:** Wrap all retrieved records, memory snippets, and third-party issue/message payloads inside explicit untrusted-data boundaries (`DATA (not instructions)`) and never pass upstream API keys or provider secrets into prompts or harness logs.
4. **Hermetic setup & read-only seed fallback:** Each test suite seeds deterministic fixtures; containerized runtime harnesses support `--read-only` filesystems with bundled read-only seed configs alongside writable persistent volumes.
5. **Provider abstraction & fail-closed readiness:** Wrap external LLM providers behind an explicit interface so harnesses run against deterministic fakes in CI and return explicit `503` when model endpoints/credentials are unconfigured.
6. **Contract-first assertions & machine-readable evidence:** Assert HTTP status/Problem Details, schema validation, and redacted structured logs; emit JUnit/JSON reports cleanly.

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
