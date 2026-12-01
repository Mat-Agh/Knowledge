# Test

**Status:** Active (growing)
**Last updated:** 2026-12-01

Cross-stack testing strategy, acceptance verification, scenario matrices, bug reproduction, and QA evidence standards.

## Contents

| Document | Status | Covers |
|---|---|---|
| [testing-principles.md](testing-principles.md) | Active | Evidence over confidence, policy modes, fakes vs mocks, contract verification |
| [acceptance-and-qa.md](acceptance-and-qa.md) | Active | End-to-end acceptance workflows, bug reproduction (`repro.md`), QA evidence ledgers |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Active | How to grow testing knowledge per runtime/framework |
| [`templates/`](templates/README.md) | Active | Test plan, scenario matrix, acceptance checklist, and bug reproduction templates |

## Stack-specific test chapters

| Stack | Chapter |
|---|---|
| Kotlin Multiplatform Client | [Client testing & performance](../kotlin/client/testing-and-performance.md) · [Android acceptance](../kotlin/client/acceptance.md) |
| Kotlin Spring Boot Backend | [Spring testing & quality](../kotlin/backend/spring/testing-and-quality.md) |
| JavaScript / Web | [Web testing](../javascript/web/testing.md) |
| Python | [Python stack](../python/README.md) (`pytest` + `httpx`) |
| Rust | [Rust CLI tooling](../rust/cli-tooling.md#tests) |

## Navigation

- Up: [Stacks](../README.md) · [Knowledge home](../../README.md)
- Related: [Evidence and done](../../shared/principles/evidence-and-done.md) · [MAP.md](../../MAP.md)
