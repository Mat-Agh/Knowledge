# Spring Boot Kotlin microservices

**Status:** Active
**Last updated:** 2026-12-30

Production conventions for Kotlin + Spring Boot microservices (`spring-kotlin-service`). Applies [../../language.md](../../language.md), [../../gradle.md](../../gradle.md), and the cross-cutting [shared foundations](../../../../shared/README.md).

## Chapters

| Area | Document | Focus |
|---|---|---|
| Principles | [principles.md](principles.md) | Clean code, KISS/DRY/SOLID/YAGNI, review-blocking invariants |
| Service architecture | [service-architecture.md](service-architecture.md) | Service ownership, one durable service vs. many, gateways without a database, feature module names |
| Package layers | [layers.md](layers.md) | Controller, Application Service, Domain, Repository, Messaging adapters |
| Persistence | [persistence.md](persistence.md) | PostgreSQL, Flyway migrations, JPA/QueryDSL, transactions, pagination |
| Coroutines & async | [coroutines-and-async.md](coroutines-and-async.md) | `coroutineScope`, `withTimeout`, `@Transactional` boundaries, dispatchers |
| Events, outbox & inbox | [events-outbox-inbox.md](events-outbox-inbox.md) | Transactional outbox, consumer idempotent inbox, Kafka DLQ conventions |
| Realtime & WebSockets | [realtime-and-websocket.md](realtime-and-websocket.md) | Redis pub/sub fanout, single-use ticket handshake, heartbeats |
| File storage & media | [file-storage-and-media.md](file-storage-and-media.md) | Presigned upload/download grants, SHA-256 integrity, size/MIME limits |
| Security | [security.md](security.md) | JWT/JWKS resource servers, `WireEnum` validation, RBAC, secrets |
| Crypto by layer | [cryptography-by-layer.md](cryptography-by-layer.md) | Envelope encryption, HMAC blind indexes, transit vs at-rest separation |
| Observability | [observability.md](observability.md) | Correlation IDs, structured JSON logs, Actuator health/metrics, OpenTelemetry |
| Testing & quality | [testing-and-quality.md](testing-and-quality.md) | Testcontainers, MockK, `@WebMvcTest`, slice & contract verification |
| Build & CI | [build-and-ci.md](build-and-ci.md) | Detekt, ktlint, multi-stage Docker images, Gradle build caching |
| Tools & commands | [tools.md](tools.md) | Local compose dependencies and Gradle check commands |
| Code samples | [code-samples.md](code-samples.md) | Reference controller, `ProblemResponse`, service, repository, tests |

## Non-negotiable API & type conventions

- Return standard RFC 9457 `ProblemResponse` bodies on errors (never leak stack traces or SQL states).
- Validate external wire enums via explicit lookup (`WireEnum` / `fromWire()`) rather than raw `Enum.valueOf()`.
- Enforce `@Transactional` boundaries in synchronous/application service boundaries, never silently split across leaked un-awaited background coroutines.

## Navigation

- Up: [Backend services](../README.md) · [Kotlin stack](../../README.md)
- Shared: [API conventions](../../../../shared/api/README.md) · [Security](../../../../shared/security/README.md)
