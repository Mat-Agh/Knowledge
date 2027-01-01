# Rust

**Status:** Active
**Last updated:** 2027-01-01

The development philosophy for Rust services and tools: the same clean
architecture as the Kotlin stacks, written as idiomatic Rust. Start with the
principles.

## Contents

| Document / Folder | Status | Covers |
|---|---|---|
| [principles.md](principles.md) | Active | Philosophy, invariants, naming, readability, how Rust differs |
| [architecture.md](architecture.md) | Active | Workspace and crate layout, layers, dependency direction, wiring |
| [types-and-errors.md](types-and-errors.md) | Active | Newtypes, enums, layer types, conversions, errors |
| [traits-and-async.md](traits-and-async.md) | Active | Traits, injection, Tokio rules, transactions |
| [services.md](services.md) | Active | Configuration, secrets, HTTP, serialisation, logging, security |
| [ai-backed-services.md](ai-backed-services.md) | Active | Services that wrap a model: rules in code, model interprets |
| [testing-and-quality.md](testing-and-quality.md) | Active | Testing policy, lints, unsafe, dependencies, CI gates |
| [code-samples.md](code-samples.md) | Active | One feature through all layers, plus the architecture guard |
| [cli-tooling.md](cli-tooling.md) | Active | Rust CLI architecture (`clap`), `SIGPIPE`, fail-closed hooks, `cargo install` |
| [`templates/`](templates/README.md) | Active | Templates for Rust CLI and crate guides |

## Related shared foundations

- [Engineering principles](../../shared/principles/README.md) · [Security](../../shared/security/README.md) · [CI/CD](../../shared/cicd/README.md)

## Navigation

- Up: [Stacks](../README.md) · [Knowledge home](../../README.md)
- Router: [MAP.md](../../MAP.md)
