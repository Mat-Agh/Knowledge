# Testing principles

**Status:** Active
**Last updated:** 2026-12-01

How we verify software honestly across automated suites, static gates, and live runtime acceptance.

## Core invariants

1. **Compile is not done.** A build, lint pass, or container build proves syntax and packaging, never runtime behavior ([Evidence and done](../../shared/principles/evidence-and-done.md)).
2. **Respect the repository's test policy.** Repositories choose one of two documented policies in `.factory/factory.yaml` (`tests: yes | no`):
   - **Standard automated pyramid:** unit tests for domain logic/mappers/policies, slice/integration tests against real dependencies (such as Testcontainers), and E2E tests for critical user journeys.
   - **Static gates and manual/live acceptance:** when a repository explicitly forbids in-process unit tests (except narrow deterministic vectors such as cryptography KATs), never add forbidden test infrastructure; enforce full compile, lint, static analysis, contract diff checks, and live environment acceptance.
3. **Never assert a fake contract.** Use fakes at external boundaries (network, third-party APIs, clocks) that accurately mirror the documented OpenAPI/AsyncAPI contract. Never encode unverified assumptions as passing tests.
4. **Deterministic tests only.** No real wall-clock sleeps, external internet calls, or shared mutable test state. Inject clocks (`Clock`), coroutine dispatchers, and isolated ports/containers.
5. **Report exact evidence.** State the exact command, environment/device, commit SHA, pass/fail counts, and skipped checks. Never claim "fully tested" when only a subset ran.

## What every feature change must cover

- Happy path matching the specification's Given/When/Then criteria
- Validation and negative cases (`400`, `401`, `403`, `404`, `409`, `422`)
- Concurrency, idempotency, and retry boundaries where applicable
- Tenant isolation (cross-tenant requests return `403` or `404` consistently without leaking existence)
- Localization/RTL and error-state UI verification for client/web surfaces

## Navigation

- Up: [Test stack](README.md)
- Related: [Acceptance and QA](acceptance-and-qa.md) · [Templates](templates/README.md)
