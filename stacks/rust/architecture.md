# Rust workspace and layers

**Status:** Active
**Last updated:** 2027-01-01

Crate layout, dependency direction and wiring for anything larger than a small
tool. A [small CLI](cli-tooling.md) may be one crate with the same layers as modules.

## Workspace layout

```text
<repo>/
  Cargo.toml              # virtual workspace: members, versions, lints
  Cargo.lock              # committed
  rust-toolchain.toml     # pinned toolchain
  clippy.toml             # disallowed methods and types
  deny.toml               # dependency policy
  apps/
    <program>/            # one per deployable binary: main, config, wiring
  crates/
    core/
      contracts/          # shapes every feature agrees on
      <concern>/          # observability, web, persistence, security
    features/
      <capability>/
        domain/           # crate <capability>-domain
        data/             # crate <capability>-data
        presentation/     # crate <capability>-presentation
  tools/                  # repository checks and helpers, in Rust
```

Create a layer crate when it has something to hold. A feature with no storage has
no `data` crate.

Every program is a workspace member. A loose `.rs` file built with `rustc`, or
reached from another crate through a `[[bin]]` path, escapes the lints, the tests
and the dependency rules.

## Inside each layer

```text
domain/src/          data/src/          presentation/src/
  lib.rs               lib.rs             lib.rs
  model/               entity/            controller/   # or command/ for a CLI
  repository/          source/            dto/
  port/                repository/        mapper/
  usecase/<name>/      adapter/
  policy/  state/      messaging/
  error/               mapper/
  di.rs                di.rs
```

A `source/` holds the queries or raw client calls; the repository or adapter above
it owns mapping and error translation. Use it when a file would otherwise do both.

## Dependency direction

```mermaid
flowchart TB
  App["apps/*: composition root"] --> Presentation["presentation"]
  App --> Data["data"]
  App --> Domain["domain"]
  App --> Core["core/*"]
  Presentation --> Domain
  Data --> Domain
  Presentation --> Core
  Data --> Core
  Domain --> Core
```

| Crate | May depend on | Never |
|---|---|---|
| `*-domain` | `core/contracts`, a short allowlist of small crates, directly or through any workspace crate | HTTP, SQL, async runtime, wire serialisation, logging setup |
| `*-data` | its own `domain`, `core/*`, drivers and clients | `presentation`, another feature |
| `*-presentation` | its own `domain`, `core/*`, web or CLI crates | `data`, another feature |
| `core/*` | `core/*` without cycles | any feature |
| `apps/*` | everything it composes | business rules |

Features never depend on each other. When one needs another's behaviour, the
consumer declares a port in its own `domain`, and the app implements that port
with the other feature's use case. Across programs, use events for facts and an
authenticated call for current decisions, as in
[Service architecture](../kotlin/backend/spring/service-architecture.md).

## Wiring

There is no container. Each layer's `di.rs` builds its private implementations and
returns trait objects; the app calls them in order.

```rust
let note_repository = note_data::di::note_repository();
let create_note = note_domain::di::create_note_use_case(note_repository);
let router = web::with_problem_details(note_presentation::note_routes(create_note));
```

The app holds `main`, configuration loading, one wiring file per feature, startup
and shutdown. It composes; it decides nothing.

## Workspace manifest

```toml
[workspace]
members = ["apps/*", "tools", "crates/core/*", "crates/features/*/*"]
resolver = "3"

[workspace.package]
edition = "2024"
rust-version = "<msrv>"
publish = false

[workspace.dependencies]
thiserror = "<version>"
note-domain = { path = "crates/features/note/domain" }

[workspace.lints.rust]
unsafe_code = "forbid"
```

```toml
# a member
[package]
name = "note-domain"
version = "0.1.0"
edition.workspace = true
rust-version.workspace = true
publish.workspace = true

[lints]
workspace = true

[dependencies]
thiserror.workspace = true
```

A virtual workspace sets `resolver` itself. Versions live only in
`[workspace.dependencies]`.

## Public surface of a library

For a crate published or shared beyond the repository, follow the
[API Guidelines checklist](https://rust-lang.github.io/api-guidelines/checklist.html):
implement common traits, keep struct fields private, use newtypes, document
errors and panics, and treat public dependencies as part of the API.

## Architecture guard

Crate boundaries stop accidental imports; a manifest edit can still add a wrong
dependency. A workspace tool reads `cargo metadata` and fails the pipeline. It
checks each direct edge against the table above, and follows every workspace crate
a `domain` crate reaches, so a web or storage crate cannot arrive indirectly
through `core` ([sample](code-samples.md#architecture-guard)).

## Sources

- [Cargo workspaces](https://doc.rust-lang.org/cargo/reference/workspaces.html)
- [Resolver in edition 2024](https://doc.rust-lang.org/edition-guide/rust-2024/cargo-resolver.html)
- [Visibility and privacy](https://doc.rust-lang.org/reference/visibility-and-privacy.html)

## Navigation

- Up: [Rust](README.md)
- Related: [Traits and async](traits-and-async.md) · [Code samples](code-samples.md)
