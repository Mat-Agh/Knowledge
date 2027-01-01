# Rust services that wrap an AI engine

**Status:** Active
**Last updated:** 2027-01-01

A service in front of a language model or agent runtime is an ordinary layered
service. Runtime lockdown and verification are in
[Hermes Agent as a reasoning runtime](../ai/hermes-agent-reasoner.md) and
[Harness architecture](../ai/harness-architecture.md). This page covers where its
code goes.

**Fixed rules live in code. The model only interprets.**

| Decided in `domain` code | Asked of the model |
|---|---|
| What the caller may do, and which actions exist | Which action the words most likely mean |
| Required fields, limits, defaults, confirmations | Values mentioned in free text |
| Whether anything is written, retried or asked again | Wording of a question or summary |

## Shape

```mermaid
flowchart LR
  Request["Request DTO"] --> UseCase["Use case"]
  UseCase --> Rules["policy/: deterministic checks"]
  Rules -- "only what rules cannot answer" --> Port["ModelPort"]
  Port --> Adapter["data/adapter: engine client"]
  Adapter -- "reply DTO" --> Parse["TryFrom: typed interpretation"]
  Parse --> UseCase
  UseCase --> Outcome["Outcome enum"]
```

## Rules

- `ModelPort` speaks in domain types: an interpretation request and an
  `Interpretation` enum. Prompts, model names and HTTP stay in the adapter.
- Try the deterministic answer first. Call the model only for what is left.
- The reply is untrusted input: parse it as a `*Dto`, convert with `TryFrom`,
  check every action and field against the allowlist, and allow at most one
  corrective retry before a safe "not understood".
- A model value may prefill a field. It never grants permission, skips a
  confirmation or silently replaces an identifier the user typed.
- Fence user and retrieved text as data. Credentials never enter a prompt.
- The outcome is an enum (`Proposal`, `Question`, `NotUnderstood`, ...), so the
  caller cannot act on free text.
- Prompts and guides are versioned files, not string literals scattered in code.
- Check the reply against a declared schema (the DTO with unknown fields
  rejected, or JSON Schema) before any field is read.
- Language rules (patterns, keyword lists, weights) are small named `policy/`
  modules, or data files validated at startup. Do not grow one file of long
  regular expressions.
- Evaluation sets are versioned apart from the rules and prompts they score, and
  are never read by production code. Do not tune a rule to one case's wording.
- An in-memory `ModelPort` makes rules verifiable without a model. Report results
  against a live model separately.

## Navigation

- Up: [Rust](README.md)
- Related: [Types and errors](types-and-errors.md) · [Safety and trust](../ai/safety-and-trust.md)
