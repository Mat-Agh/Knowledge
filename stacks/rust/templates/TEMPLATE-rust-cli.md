<!--
Use for: Documenting a Rust CLI tool or subcommand pattern.
Delete all HTML hint comments before committing.
-->

# <CLI / Tool Name>

**Status:** Active
**Last updated:** YYYY-MM-DD

## Subcommands & exit codes

| Command | Exit `0` | Non-zero |
|---|---|---|
| `<bin> <subcmd>` | Success | Failure / blocked (`2` for guard hooks) |

## Gates

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
```
