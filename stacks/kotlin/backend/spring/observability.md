# Service observability

**Status:** Active
**Last updated:** 2026-12-01

Structured logging, distributed tracing, health probes, and metrics conventions for Spring Boot Kotlin services.

## Logging and correlation

- Emit structured JSON logs in non-local environments (`logstash-logback-encoder` or Spring structured logging).
- Propagate W3C `traceparent` / `X-Request-Id` across HTTP controllers, WebClient calls, and Kafka headers (`MDC`).
- **Strict PII filter:** Never log bearer tokens, passwords, raw encryption keys, request bodies containing confidential fields, or unbounded query payloads. Log opaque entity IDs, status codes, error codes, and elapsed milliseconds.

## Health probes & metrics

- Expose separate Kubernetes/Compose readiness (`/actuator/health/readiness`) and liveness (`/actuator/health/liveness`) endpoints; liveness must NOT fail merely because an external dependency briefly blips unless recovery requires pod restart.
- Export Prometheus/Micrometer metrics on HTTP latencies, Kafka consumer lag, DB connection pool saturation (HikariCP), and outbox backlog size.
- Restrict management/metrics endpoints to an internal port or authenticated network boundary — never expose full `/actuator` mappings publicly.

## Navigation

- Up: [Spring Boot Kotlin](README.md)
- Shared: [Shared engineering principles](../../../../shared/principles/engineering.md)
