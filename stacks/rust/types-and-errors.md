# Rust types and errors

**Status:** Active
**Last updated:** 2027-01-01

## Types

- **Parse, do not validate.** Turn raw input into a domain type once
  (`NoteTitle::try_from(text)`); everything after it trusts the type.
- **Newtypes** for identifiers and quantities, so two `Uuid`s or two numbers
  cannot be swapped.
- **Enums** for states and outcomes, with the data each one needs. Avoid pairs of
  `bool` or `Option` that allow impossible combinations.
- **Exhaustive matches** on your own enums: no `_` arm that hides a new variant.
- **No meaningless `Default`.** Derive it only when the default is a valid value.
- **Borrow to read, own to keep.** Take `&str` or `&T` to look at a value and an
  owned value to store it. `clone()` is acceptable when it keeps code clear.
- Numeric conversions use `From` / `TryFrom`; avoid `as` where it can truncate.

## Wire, storage and domain types

| Type | Lives in | Derives |
|---|---|---|
| Domain model | `domain/model/` | `Debug`, `Clone`, comparisons; no serde |
| `*Dto` | `presentation/dto/`, or `data/` for outbound wire shapes | serde |
| `*Entity` | `data/entity/` | storage derives |

Conversions are `From` or `TryFrom` implementations in the adapter's `mapper/`
folder. Domain crates never know the other two. A conversion that needs extra
context is a plain function there, not a mapper object.

## User-facing text

Domain code returns outcomes and stable codes, not sentences. Reply texts live in
one catalogue per language (resource files, or a `text/` module) in the edge crate
that renders them, keyed by the outcome so a missing translation fails the build
or a check.

## Errors

- One error enum per use case or boundary, declared with
  [`thiserror`](https://docs.rs/thiserror). No `String` errors, no
  `Box<dyn Error>` in a public signature.
- `anyhow` is for the outermost layer only: `main`, tools and one-off startup,
  where an error is reported and not handled.
- Each layer translates: a driver error becomes a `RepositoryError` in `data`; the
  use case error wraps it; `presentation` maps the use case error to a status and
  a stable `snake_case` code ([Problem Details](../../shared/api/errors.md)).
- A broken unique rule is its own repository error (`Conflict`), which the use
  case turns into the domain outcome (`409`), not into "unavailable". The store
  checks and writes atomically; a separate "does it exist" read races.
- Keep the cause as `#[source]` for logs. Never put causes, queries or paths in a
  response.
- A handler returns `Result` with an error type, never a ready-made JSON body as
  the error.
- Use `?` to propagate. Handle an error once: return it or log it, not both.
- `unwrap`, `expect`, `panic!` and slicing by untrusted index are not error
  handling. A startup invariant that truly cannot fail may use `expect` with an
  `#[expect(clippy::expect_used, reason = "...")]` that says why.
- Errors meant for callers are meaningful, implement `std::error::Error`, and are
  `Send + Sync`
  ([C-GOOD-ERR](https://rust-lang.github.io/api-guidelines/interoperability.html#c-good-err)).

## Navigation

- Up: [Rust](README.md)
- Related: [Code samples](code-samples.md) · [API errors](../../shared/api/errors.md)
