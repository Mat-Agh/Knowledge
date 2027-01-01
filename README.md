# Knowledge

**Status:** Active — v1.0.0
**Last updated:** 2026-12-01
**Latest release:** [Latest release](https://github.com/Mat-Agh/knowledge/releases/latest)

Centralized engineering, product, business, design, test, and AI agentic development knowledge for [Product Factory](https://github.com/Mat-Agh/product-factory)-managed repositories.

Instead of copying stack handbooks into every product or service repository, repositories store only **project-specific truth** (`CURRENT_STATE.md`, development history, architecture, ADRs, feature contracts, symbol references, and project runbooks) and link to a release of this repository for reusable stack standards, guides, templates, and skills.

## Start here

| For | Read |
|---|---|
| Humans & agents new to this repository | [Philosophy](PHILOSOPHY.md) |
| Contributing knowledge, templates, or skills | [Contributing guide](CONTRIBUTING.md) |
| AI agent entry rules | [AGENTS.md](AGENTS.md) |
| Finding the right stack or guide quickly | [MAP.md](MAP.md) |
| Authoring reusable document templates | [Templates index](templates/README.md) |
| Authoring reusable AI skills | [Skills index](skills/README.md) |
| Cross-cutting engineering standards | [Shared foundations](shared/README.md) |

## Stacks

Every stack lives under `stacks/<stack>/` with its own `README.md` index and `templates/` directory.

| Stack | Folder | Status | Covers |
|---|---|---|---|
| **Product** | [`stacks/product/`](stacks/product/README.md) | Active | Product docs, three-horizon architecture, requirements, delivery, lifecycle, writing guide, templates |
| **Business** | [`stacks/business/`](stacks/business/README.md) | Scaffold | Commercial model, packaging, licensing, business decisions, open questions, templates |
| **Design** | [`stacks/design/`](stacks/design/README.md) | Scaffold | Brand, design tokens, components, screen blueprints, UX specs, prototypes, templates |
| **Test** | [`stacks/test/`](stacks/test/README.md) | Active (growing) | Testing philosophy, QA evidence gates, acceptance matrices, bug repro templates |
| **Kotlin** | [`stacks/kotlin/`](stacks/kotlin/README.md) | Active | Kotlin language, Gradle, KMP/Android/iOS Compose MVI client, Spring Boot services |
| **PHP** | [`stacks/php/`](stacks/php/README.md) | Scaffold | Structure and templates for PHP applications and packages |
| **JavaScript** | [`stacks/javascript/`](stacks/javascript/README.md) | Active | TypeScript/JavaScript conventions, static web apps (React/Next.js/pnpm), Node scaffold |
| **Python** | [`stacks/python/`](stacks/python/README.md) | Active (growing) | Python `uv`/Hatchling packaging, FastAPI services, `pytest`, tooling templates |
| **Rust** | [`stacks/rust/`](stacks/rust/README.md) | Active | Rust development philosophy: clean architecture, services, CLI tooling, testing and quality |
| **AI** | [`stacks/ai/`](stacks/ai/README.md) | Active | AI agentic workflows, instructions, memory, safety & trust, skills/MCP, harnesses |

## Cross-cutting shared foundations

| Area | Folder | Covers |
|---|---|---|
| Principles | [`shared/principles/`](shared/principles/README.md) | General engineering invariants, documentation craft, evidence and "done" |
| API contracts | [`shared/api/`](shared/api/README.md) | HTTP conventions, Problem Details errors, domain event envelopes |
| Security | [`shared/security/`](shared/security/README.md) | Data classification, cryptography, transport and identity, threat modeling |
| CI/CD | [`shared/cicd/`](shared/cicd/README.md) | GitFlow, pipelines, MR/PR approval, supply chain, environments, runners |

## How Product Factory uses this repository

1. Product Factory maps each project module's `stack` in `.factory/factory.yaml` to the matching `stacks/<stack>/` and `shared/` folders in this repository.
2. When Product Factory installs into or updates a repository, it links the repository's `docs/README.md`, `AGENTS.md`, and `.factory/factory.yaml` to the **latest release** of `Mat-Agh/knowledge` (`https://github.com/Mat-Agh/knowledge/releases/latest` and pinned tag links).
3. Agents working on a project navigate to the project's own docs first for repo-specific facts, and consult the referenced stack folder in `Mat-Agh/knowledge` for stack conventions, patterns, templates, and checklists.
4. When a project uncovers a reusable lesson across repositories, the job proposes promoting that lesson here via a reviewed PR rather than duplicating stack guides across product repos.
