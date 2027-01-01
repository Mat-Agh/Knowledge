# Knowledge map

**Status:** Active
**Last updated:** 2027-01-01

Find the exact folder or document without scanning the entire repository.

## Question-to-document router

| I need to… | Go to |
|---|---|
| Understand why this repo exists and how truth is split from product repos | [PHILOSOPHY.md](PHILOSOPHY.md) |
| Add or update knowledge docs, templates, or skills | [CONTRIBUTING.md](CONTRIBUTING.md) · [AGENTS.md](AGENTS.md) |
| Copy a template to write a new knowledge doc, guide, skill, or checklist | [templates/README.md](templates/README.md) |
| Author or use a reusable AI agent skill | [skills/README.md](skills/README.md) · [skills/HOW_TO_WRITE_SKILLS.md](skills/HOW_TO_WRITE_SKILLS.md) |
| Check general engineering invariants, KISS/DRY/SOLID/YAGNI, or "done" criteria | [shared/principles/README.md](shared/principles/README.md) |
| Design HTTP APIs, Problem Details errors, or domain events | [shared/api/README.md](shared/api/README.md) |
| Name URL paths and choose audience prefixes | [shared/api/http-conventions.md](shared/api/http-conventions.md) |
| Decide how many backend services to run, or name feature modules | [stacks/kotlin/backend/spring/service-architecture.md](stacks/kotlin/backend/spring/service-architecture.md) |
| Check data classification, cryptography, TLS/mTLS, or threat modeling | [shared/security/README.md](shared/security/README.md) |
| Design GitFlow, CI/CD pipelines, supply chain, or deployment rules | [shared/cicd/README.md](shared/cicd/README.md) |
| Write PRDs, feature specs, scenarios, ADRs, or run product repos | [stacks/product/README.md](stacks/product/README.md) |
| Structure commercial models, packages, licensing, or business decisions | [stacks/business/README.md](stacks/business/README.md) |
| Structure brand, design tokens, screen blueprints, or UX specs | [stacks/design/README.md](stacks/design/README.md) |
| Design test strategy, acceptance matrices, QA plans, or bug repros | [stacks/test/README.md](stacks/test/README.md) |
| Build Kotlin / Gradle / KMP (Android/iOS/Compose MVI) or Spring Boot services | [stacks/kotlin/README.md](stacks/kotlin/README.md) |
| Work on PHP applications or packages (scaffold) | [stacks/php/README.md](stacks/php/README.md) |
| Build JavaScript / TypeScript / React / Next.js / pnpm web apps | [stacks/javascript/README.md](stacks/javascript/README.md) |
| Build Python packages (`uv`, Hatchling, FastAPI, `pytest`) | [stacks/python/README.md](stacks/python/README.md) |
| Apply the Rust development philosophy (services, layers, errors, async, lints) | [stacks/rust/principles.md](stacks/rust/principles.md) |
| Lay out a Rust workspace with clean architecture layers | [stacks/rust/architecture.md](stacks/rust/architecture.md) |
| Build Rust CLIs and kept developer tools | [stacks/rust/cli-tooling.md](stacks/rust/cli-tooling.md) |
| Design AI agentic workflows, instructions, memory, safety, MCP, or harness standards | [stacks/ai/README.md](stacks/ai/README.md) |
| Run Hermes Agent as a locked-down headless reasoning runtime behind a platform | [stacks/ai/hermes-agent-reasoner.md](stacks/ai/hermes-agent-reasoner.md) |
| Plan AI coding work around Claude peak hours and other providers' busy times | [stacks/ai/usage-rush-hours.md](stacks/ai/usage-rush-hours.md) |

## Product Factory stack mapping

[Product Factory](https://github.com/Mat-Agh/product-factory) maps module `stack` names in `.factory/factory.yaml` to folders in this repository:

| Product Factory stack | Primary folder(s) | Shared foundations |
|---|---|---|
| `product`, `product-docs` | [`stacks/product/`](stacks/product/README.md), [`stacks/business/`](stacks/business/README.md), [`stacks/design/`](stacks/design/README.md) | `shared/principles/`, `shared/cicd/`, `stacks/ai/` |
| `business` | [`stacks/business/`](stacks/business/README.md) | `shared/principles/`, `stacks/product/` |
| `design` | [`stacks/design/`](stacks/design/README.md) | `shared/principles/`, `stacks/product/` |
| `test` | [`stacks/test/`](stacks/test/README.md) | `shared/principles/`, `shared/security/` |
| `kotlin` | [`stacks/kotlin/`](stacks/kotlin/README.md) | `shared/principles/`, `shared/api/`, `shared/security/`, `shared/cicd/`, `stacks/ai/`, `stacks/rust/` |
| `kmp-android-client` | [`stacks/kotlin/client/`](stacks/kotlin/client/README.md), [`stacks/kotlin/`](stacks/kotlin/README.md) | `shared/principles/`, `shared/api/`, `shared/security/`, `shared/cicd/`, `stacks/test/`, `stacks/ai/`, `stacks/rust/` |
| `spring-kotlin-service` | [`stacks/kotlin/backend/spring/`](stacks/kotlin/backend/spring/README.md), [`stacks/kotlin/`](stacks/kotlin/README.md) | `shared/principles/`, `shared/api/`, `shared/security/`, `shared/cicd/`, `stacks/test/`, `stacks/ai/`, `stacks/rust/` |
| `php` | [`stacks/php/`](stacks/php/README.md) | `shared/principles/`, `shared/api/`, `shared/security/`, `shared/cicd/`, `stacks/test/`, `stacks/ai/` |
| `javascript`, `typescript-web` | [`stacks/javascript/`](stacks/javascript/README.md), [`stacks/javascript/web/`](stacks/javascript/web/README.md) | `shared/principles/`, `shared/api/`, `shared/security/`, `shared/cicd/`, `stacks/test/`, `stacks/ai/` |
| `python`, `harness-package` | [`stacks/python/`](stacks/python/README.md) | `shared/principles/`, `shared/api/`, `shared/security/`, `shared/cicd/`, `stacks/ai/`, `stacks/test/` |
| `rust` | [`stacks/rust/`](stacks/rust/README.md) | `shared/principles/`, `shared/security/`, `shared/cicd/`, `stacks/test/`, `stacks/ai/` |
| `ai` | [`stacks/ai/`](stacks/ai/README.md) | `shared/principles/`, `shared/security/`, `shared/cicd/` |
| `generic`, `workspace-router` | [`shared/principles/`](shared/principles/README.md), [`stacks/ai/`](stacks/ai/README.md) | `shared/api/`, `shared/security/`, `shared/cicd/`, `stacks/rust/` |

## Navigation

- Up: [README](README.md)
- Next: [PHILOSOPHY.md](PHILOSOPHY.md) · [CONTRIBUTING.md](CONTRIBUTING.md)
