# Rust engineering principles

**Status:** Active and mandatory
**Last updated:** 2027-01-01

The development philosophy for Rust programs: services, gateways, agents,
installers and tools. It is the Rust form of the architecture used by the
[Spring services](../kotlin/backend/spring/principles.md) and the
[client](../kotlin/client/principles.md), and it applies the
[shared engineering principles](../../shared/principles/engineering.md).
Exceptions are written down in the owning repository.

## Philosophy

1. **A person can read it.** A new maintainer finds a behaviour from the folder
   tree and follows it without running the program. Code is written for that
   reader before it is written to be short.
2. **Simple before clever.** Plain structs, enums, traits and functions. Macros,
   type-level programming and deep generics need a reason a reviewer accepts.
3. **The compiler enforces the design.** A rule that can be a crate boundary, a
   type or a lint is one, and is not left to review.
4. **Rules are code; adapters are details.** Business decisions do not know about
   HTTP, SQL, files, command lines or model engines.
5. **Make wrong states unrepresentable.** Validate once at the edge, then carry
   types that cannot be invalid.
6. **Fail closed and say why.** No silent fallback, no swallowed error.
7. **Follow the language.** Where a habit from another language fits Rust badly,
   use what Rust does instead and write the reason down (see below).

## Review-blocking invariants

- Dependencies point to `domain`. Every use case, repository and port is a trait.
- One main type per file. Folders group files by concern.
- Wire, storage and domain types are separate, with their own suffixes.
- No `unwrap`, `expect` or `panic!` on a path that input or the environment can reach.
- `unsafe` is forbidden unless an isolated crate is approved for it.
- No global mutable state, no service locator, no detached tasks.
- No code, field, flag or dependency "for later" (YAGNI), and one owner for every
  rule and shape (DRY).

## Where Rust differs

| Habit from Kotlin or Java | In Rust | Why |
|---|---|---|
| DI container with `@Bean` | Constructor functions in `di/`, composed by the app | Wiring is ordinary code the compiler checks |
| `internal` implementation class | `pub(crate)` struct, returned as a trait object | Visibility is per module and crate |
| Package layers in one module | One crate per layer | Modules cannot stop an import; crates can |
| Class hierarchies and abstract bases | Traits, composition, enums | There is no implementation inheritance |
| Exceptions | `Result` with a typed error per layer | Failures are part of the signature |
| Nullable types | `Option`, or an enum that names each state | Absence is explicit |
| Extension mapper functions | `From` / `TryFrom` impls in `mapper/` | The standard conversion traits |
| Sealed interface of states | `enum` with data, matched exhaustively | The compiler finds the missing case |
| Getters and setters for everything | Public fields on plain data; private fields where an invariant exists | Encapsulate invariants, not data |
| Builders by default | Struct literals; a builder only for many optional settings | Less code to read |

## Naming

Casing and conversion names follow the
[Rust API Guidelines](https://rust-lang.github.io/api-guidelines/naming.html):
`snake_case` items and files, `UpperCamelCase` types, acronyms as words
(`HttpClient`), `as_` / `to_` / `into_` conversions, no `get_` on getters.

| Suffix or name | Meaning | Example |
|---|---|---|
| Plain name | Domain model | `Note` |
| `*Dto` | Wire format, including model engine replies | `CreateNoteRequestDto` |
| `*Entity` | Stored row or document | `NoteEntity` |
| `*Repository` / `*RepositoryImpl` | Persistence trait / implementation | `NoteRepository` |
| `*Port` / `*Adapter` | Other outbound capability / implementation | `ModelPort` |
| `*UseCase` / `*UseCaseImpl` | Use case trait / implementation | `CreateNoteUseCase` |
| `*Command` / `*Result` | Use case input and output | `CreateNoteCommand` |
| `*Error` | Error type of one layer or use case | `CreateNoteError` |

The `Impl` suffix is unusual in Rust. It is kept so every stack in a polyrepo
shares one vocabulary. When a second implementation exists, name it for what
differs (`InMemoryNoteRepository`). Avoid a `Result` suffix on a type that is a
`std::result::Result` alias.

Feature names follow
[Naming feature modules](../kotlin/backend/spring/service-architecture.md#naming-feature-modules).

## Readability

- One main type per file, with its small `impl` blocks. A trait and its
  implementation are separate files.
- A file past about 200 lines, or a function past about 50, is a signal to split.
  Clippy's `too_many_lines` is the hard stop.
- `lib.rs` and module files only declare and re-export, so a caller writes
  `note_domain::Note`, not the folder path.
- Use `name.rs` next to a `name/` folder, never `mod.rs`.
- Items are private by default; widen to `pub(crate)`, then `pub`, only as needed.
- Public items have a `///` comment when the name does not say it all. Comments
  explain why, not what.
- No wildcard imports, except `use super::*` in a test module.

## Design discipline

KISS, DRY, SOLID and YAGNI as in the
[shared principles](../../shared/principles/engineering.md#design-discipline-review-blocking).
In Rust terms: a trait stays narrow, a generic parameter needs two real uses, and
a proc macro of your own needs an ADR.

Patterns worth using when a real problem calls for them: newtype, enum state
machine, strategy (a trait), adapter, decorator (a trait implementation that wraps
another, for retries, metrics or caching), and builder. Do not add a pattern to
look architectural.

## Before every merge request

- [ ] Each feature has one owner; no feature depends on another
- [ ] `domain` has no framework, storage or wire dependency
- [ ] Traits in `domain`, implementations private, `di/` returns trait objects
- [ ] One main type per file; no `mod.rs`
- [ ] Errors are typed, mapped at each boundary, and carry a stable code at the edge
- [ ] Format, Clippy, architecture guard, dependency checks and policy tests pass
- [ ] Contracts and docs changed in the same change

## Navigation

- Up: [Rust](README.md) · [Stacks](../README.md)
- Next: [Architecture](architecture.md)
