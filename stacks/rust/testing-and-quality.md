# Rust testing and quality

**Status:** Active
**Last updated:** 2027-01-01

## Testing policy

The policy is a product decision, recorded in the repository's `AGENTS.md`, with
the same two choices as
[Spring testing](../kotlin/backend/spring/testing-and-quality.md#testing-policy).
Agents never add tests the policy forbids, and never skip tests it requires.

| Where the policy asks for tests | Put them |
|---|---|
| Domain rules and use cases, with in-memory trait implementations | `#[cfg(test)]` module next to the code |
| Repositories and HTTP contracts, against real dependencies | the crate's `tests/` folder |
| Public examples of a library | doc tests |

## Gates

```bash
cargo fmt --all --check
CARGO_BUILD_WARNINGS=deny cargo clippy --workspace --all-targets --locked   # Cargo 1.97+
cargo build --workspace --locked
cargo run -p tools            # architecture guard
cargo deny check              # advisories, licences, bans, sources
cargo test --workspace --locked   # when the policy has tests
```

On an older Cargo use `cargo clippy -- -D warnings`.

## Lints

Lints are set once for the workspace and inherited by every member.

```toml
[workspace.lints.rust]
unsafe_code = "forbid"
unreachable_pub = "warn"
missing_debug_implementations = "warn"

[workspace.lints.clippy]
all = { level = "warn", priority = -1 }
pedantic = { level = "warn", priority = -1 }
unwrap_used = "warn"
expect_used = "warn"
panic = "warn"
dbg_macro = "warn"
print_stdout = "warn"
print_stderr = "warn"
mod_module_files = "warn"
allow_attributes_without_reason = "warn"
module_name_repetitions = "allow"   # suffixes are deliberate
missing_errors_doc = "allow"
```

`--all-targets` lints test code too, so let tests unwrap and panic:

```toml
# clippy.toml
allow-unwrap-in-tests = true
allow-expect-in-tests = true
allow-panic-in-tests = true
```

These cover test functions and `#[cfg(test)]` code. A file in `tests/` that has
helper functions starts with `#![cfg(test)]` so the helpers are covered.

`restriction` lints are picked one by one, never enabled as a group
([Clippy usage](https://doc.rust-lang.org/clippy/usage.html)). Silence a lint at
the smallest scope with `#[expect(..., reason = "...")]`. CLI output crates allow
the print lints for their output module. No crate-wide allow list: it hides the
next violation too.

## Unsafe code

`unsafe` is forbidden. Use a safe wrapper crate for system calls (for example
[`rustix`](https://docs.rs/rustix) for process and user ids) before writing a
foreign declaration. If a foreign interface needs it, isolate it in one small
crate with a safe API, opt that crate out explicitly, and give every block a
`// SAFETY:` comment stating why it is sound. Edition 2024 requires `unsafe`
blocks inside `unsafe fn` to be marked.

## Dependencies

- Prefer the standard library, then a few well-maintained crates. A new
  dependency states what it replaces and what it pulls in.
- Versions in `[workspace.dependencies]`, `Cargo.lock` committed, CI uses
  `--locked`.
- Turn off default features that are not used. Your own feature flags are additive.
- [`cargo-deny`](https://embarkstudios.github.io/cargo-deny/) fails the pipeline
  on known advisories, disallowed licences and unknown sources.

## CI guards worth writing

Keep them in Rust, in `tools/`:

- dependency direction between crates ([sample](code-samples.md#architecture-guard));
- every member inherits workspace lints and versions;
- no `mod.rs`, and no `pub` implementation type outside what `di.rs` returns;
- contract files changed together with the DTOs they describe.

## Navigation

- Up: [Rust](README.md) · [Test stack](../test/README.md)
- Shared: [CI/CD](../../shared/cicd/README.md) · [Evidence and done](../../shared/principles/evidence-and-done.md)
