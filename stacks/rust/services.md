# Rust services

**Status:** Active
**Last updated:** 2027-01-01

Edges of a long-running program. API shapes follow the
[shared API conventions](../../shared/api/README.md), and security follows the
[shared security pages](../../shared/security/README.md). CLI programs follow
[CLI tooling](cli-tooling.md).

## Configuration and secrets

- One typed configuration per app, read and validated at startup. Invalid or
  missing values stop the program with the name of the setting, never its value.
- Only the app reads environment variables and files. Enforce it:

```toml
# clippy.toml, with the test settings from testing-and-quality.md
disallowed-methods = [
  { path = "std::env::var", reason = "configuration is loaded by the app" },
  { path = "std::env::var_os", reason = "configuration is loaded by the app" },
]
```

- Secrets arrive as files or injected variables, are wrapped in a type whose
  `Debug` redacts (for example [`secrecy`](https://docs.rs/secrecy)), and never
  reach git, logs, errors or metrics.

## HTTP

- [`axum`](https://docs.rs/axum) with `tower` middleware is the default.
- A handler extracts, builds a command, calls one use case and maps the outcome.
  No rules and no queries.
- One `core/web` crate owns the error body of the
  [shared contract](../../shared/api/errors.md). Handlers return
  `Result<_, ProblemError>`; body and identity extractor rejections, unknown paths
  and wrong methods use the same shape.
- Identity comes from an authentication layer as a typed principal, never from a
  body.
- Set body size, timeout and concurrency limits. Provide separate liveness and
  readiness endpoints; readiness fails closed when configuration or a required
  dependency is missing.

## Serialisation

- [`serde`](https://serde.rs) only on DTOs, entities and configuration.
- Wire fields are `camelCase`, enum values `snake_case`, timestamps UTC ISO-8601.
- Use `deny_unknown_fields` for configuration and for input that must be exact.
  Leave it off where a newer peer may add fields.
- Size-limit input before parsing it.

## Persistence and clients

- Parameterised queries only; never build SQL from input.
- Migrations are versioned and run as an explicit step.
- One HTTP client per destination, reused, with timeouts and TLS verification on.

## Logging and metrics

- [`tracing`](https://docs.rs/tracing) with structured fields, JSON outside local
  development. Libraries emit; only the app installs a subscriber.
- One span per request or job with a correlation ID. Use
  `#[instrument(skip_all)]` and add the safe fields by name, so a new argument is
  not logged by accident.
- Log identifiers, codes and durations; never tokens, bodies or private content.

## Security

- Authorization is checked in the use case and fails closed.
- Compare secrets in constant time; use audited cryptography crates behind one
  `core/security` crate and never write your own primitives.
- Check user-supplied paths stay inside their root. Run external programs with an
  argument list, never through a shell string.

## Navigation

- Up: [Rust](README.md)
- Related: [Testing and quality](testing-and-quality.md) · [AI-backed services](ai-backed-services.md)
