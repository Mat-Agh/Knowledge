# API contracts

**Status:** Active
**Last updated:** 2026-12-30

Design-first HTTP, error, and domain-event contracts shared by backend and client stacks.

| Page | Covers |
|---|---|
| [http-conventions.md](http-conventions.md) | Audience prefixes and versions, path naming and nesting, no secrets in URLs, cursor pagination, OpenAPI-first changes |
| [errors.md](errors.md) | RFC 9457 Problem Details (`application/problem+json`), error codes, tenant opacity |
| [events.md](events.md) | Event envelope, outbox/inbox guarantees, AsyncAPI and schema sync |

## Navigation

- Up: [Shared foundations](../README.md)
- Related: [Spring Boot services](../../stacks/kotlin/backend/spring/README.md) · [Web API client](../../stacks/javascript/web/api-client.md)
