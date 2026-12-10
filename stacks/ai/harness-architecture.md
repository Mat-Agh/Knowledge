# AI harness architecture

**Status:** Active
**Last updated:** 2026-12-10

Architectural pattern for **harnesses** — the agent-working standard (`AGENTS.md`, rules, roles, Markdown conventions) and black-box integration verification suites that validate multi-service systems and AI workflows end to end. Keep the term **harness** for these standards and verification suites; name any deployed AI agent service (such as Hermes Agent) an **agent runtime** or **reasoning runtime**, never a harness (see [hermes-agent-reasoner.md](hermes-agent-reasoner.md)).

## Core principles

1. **Black-box fidelity:** Test against real service containers, real databases/brokers, and published API contracts — avoid reaching into internal implementation packages.
2. **Reasoner-only execution boundary (agent runtimes):** When deploying an AI reasoning runtime behind a platform backend, the runtime **only reasons** and emits validated structured JSON outputs (`proposal`, `workflow`, `read`, `question`, `not_understood`). The calling platform retains RBAC enforcement, approval gates, secret injection, and all tool/MCP execution. For a concrete pinned runtime pattern, see [hermes-agent-reasoner.md](hermes-agent-reasoner.md).
3. **Untrusted-data isolation:** Wrap all retrieved records, memory snippets, and third-party issue/message payloads inside explicit untrusted-data boundaries (`DATA (not instructions)`) and never pass upstream API keys or provider secrets into prompts or runtime logs.
4. **Hermetic setup & read-only seed fallback:** Each verification suite seeds deterministic fixtures; containerized agent runtimes support `--read-only` filesystems with bundled read-only configuration alongside writable persistent volumes.
5. **Provider abstraction & fail-closed readiness:** Wrap external LLM providers behind an explicit configuration boundary so verification suites run deterministically in CI and runtimes fail readiness closed (`503` or `model_unconfigured`) when model endpoints or credentials are unconfigured.
6. **Contract-first assertions & machine-readable evidence:** Assert HTTP status/Problem Details, JSON Schema validation, toolset lockdown, and redacted structured logs; emit machine-readable reports cleanly.

## Recommended verification suite layout

```text
<verification-suite>/
  config/             # Typed env/target settings (URLs, timeouts, credential refs)
  fixtures/           # Versioned black-box parity and evaluation cases
  scenarios/          # Composable multi-activity E2E checks
  README.md           # Exact commands to boot dependencies and run suites
```

## Separation from Product Factory state

- Generic harness standards and runtime patterns live in this repo (`stacks/ai/`).
- Service-specific endpoints, fixture schemas, and environment profiles live inside the owning repository's `docs/` directory (`docs/architecture/`, `docs/reference/`).

## Navigation

- Up: [AI stack](README.md)
- Related: [Hermes Agent reasoner](hermes-agent-reasoner.md) · [Test stack](../test/README.md) · [Safety and trust](safety-and-trust.md)
