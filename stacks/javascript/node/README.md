# Node.js runtime

**Status:** Scaffold
**Last updated:** 2026-12-01

Conventions for Node.js services, CLI packages, and TypeScript backend workers. Shared baseline rules live in [../language.md](../language.md) and [../../../shared/api/README.md](../../../shared/api/README.md).

## Planned chapters

- Runtime and ESM module boundaries (`"type": "module"`, LTS Node pinning, lockfile discipline)
- HTTP framework conventions, schema validation (Zod), and Problem Details errors
- Worker queues, structured JSON logging, and graceful shutdown (`SIGTERM` / `SIGINT`)
- Testing with Node's built-in test runner / Vitest

Contributions follow [templates/README.md](../templates/README.md) and the repository [CONTRIBUTING.md](../../../CONTRIBUTING.md).

## Navigation

- Up: [JavaScript stack](../README.md)
- Sibling: [Web frontend](../web/README.md)
