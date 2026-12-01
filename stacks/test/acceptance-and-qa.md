# Acceptance testing and QA workflow

**Status:** Active
**Last updated:** 2026-12-01

Structured procedures for reproducing bugs, building scenario matrices, and running live acceptance tests across integrated systems.

## Bug reproduction (`repro.md`)

Before fixing a bug, verify it on a clean environment:
1. Record the exact trigger, environment/build SHA, and observed vs expected behavior.
2. Capture reproduction steps or a failing minimal automated test.
3. Report `REPRODUCED` or `NOT REPRODUCED` without patching the code during reproduction.

## Live acceptance testing

For client, web, and multi-service stacks, live acceptance tests run against a clean target stack (never mocking away the integration under test):

1. **Record baseline:** app/service build version, backend/harness commit SHAs, environment topology, and device/browser target.
2. **Fresh install / cold start:** verify startup, TLS/trust boundaries, and fail-closed startup when required config or secrets are absent.
3. **Core user journeys:** exercise auth, onboarding, primary mutations, realtime reconnect/resync, and failure/offline recovery.
4. **Role & boundary checks:** verify unauthorized roles receive `403` and cross-tenant isolation holds.
5. **Sign-out / cleanup:** confirm tokens, caches, subscriptions, and temporary sessions clear properly.
6. **Record ledger:** document every command, screenshot/log evidence, and failure in the project's acceptance ledger (`docs/qa/` or `docs/features/IMPLEMENTATION_STATUS.md`).

## Navigation

- Up: [Test stack](README.md)
- Related: [Testing principles](testing-principles.md) · [Templates](templates/README.md)
