# Changelog

All notable changes to this knowledge repository are documented in this file.

## [Unreleased]

### Added
- Added the Rust development philosophy under [`stacks/rust/`](stacks/rust/README.md): principles, workspace and layer architecture, types and errors, traits and async, services, AI-backed services, testing and quality, and compiled code samples with an architecture guard. It replaces the `crates/` and `testing/` placeholders.
- Added [`stacks/ai/usage-rush-hours.md`](stacks/ai/usage-rush-hours.md) and its interactive timetable [`stacks/ai/usage-rush-hours.html`](stacks/ai/usage-rush-hours.html), comparing Claude's official weekday peak with estimated busy times for Gemini (Antigravity), Grok Build (formerly Cursor) and ChatGPT/Codex.
- Added [`stacks/ai/hermes-agent-reasoner.md`](stacks/ai/hermes-agent-reasoner.md) covering Nous Research Hermes Agent (v1.0.0) as a headless reasoning runtime: pinned image digests, API-server-only deployment (`--no-supervise --external-supervisor`), custom OpenAI-compatible models with deterministic `extra_body` and `reasoning_effort: none`, zero-toolset (`platform_toolsets.api_server: []`) and multi-tenant memory lockdown verified via `/v1/toolsets`, injecting provider guides in `instructions` because `skills.auto_load` is skipped when skill tools are disabled, runs API lifecycle (`202`, `409`, `429`, `replayed=true`), open-session retention behavior, caller-side JSON Schema validation, and two-tier verification separating fixture-backed pipeline checks from live-model evaluation.
- Added [`stacks/ai/templates/TEMPLATE-hermes-config-lockdown.md`](stacks/ai/templates/TEMPLATE-hermes-config-lockdown.md) and [`stacks/ai/templates/TEMPLATE-hermes-soul.md`](stacks/ai/templates/TEMPLATE-hermes-soul.md).

### Changed
- Tightened the Kotlin client presentation pattern in [`stacks/kotlin/client/presentation-mvi.md`](stacks/kotlin/client/presentation-mvi.md): one action path through `onScreenAction` and its handler, one event path through `onScreenEvent`, app-level events, lifecycle observers, shared `UiState`, and `<Feature>Navigation` naming; aligned the client index, architecture diagram and code sample.
- Clarified harness (agent-working standard and black-box verification suites) versus agent runtime terminology in [`stacks/ai/harness-architecture.md`](stacks/ai/harness-architecture.md) and [`stacks/ai/README.md`](stacks/ai/README.md), made the reasoner-only principle runtime-neutral, and linked to [`stacks/ai/hermes-agent-reasoner.md`](stacks/ai/hermes-agent-reasoner.md).
- Expanded [`shared/api/http-conventions.md`](shared/api/http-conventions.md) with path naming rules (no service names, plural kebab-case nouns, nesting limit, categories as filters), a ban on secrets in URLs, and the deliberate differences from public API guidelines.
- Expanded [`stacks/kotlin/backend/spring/service-architecture.md`](stacks/kotlin/backend/spring/service-architecture.md) with guidance on one durable service versus many, gateways without a database, and conventional feature module names.
- Updated [`MAP.md`](MAP.md) and [`stacks/ai/templates/README.md`](stacks/ai/templates/README.md) indexes.

## [1.1.0] - 2026-12-02

### Added
- Added [`stacks/python/containers-and-runtime.md`](stacks/python/containers-and-runtime.md) covering multi-stage `uv` container images, non-root `--read-only` execution with writable volumes/seed fallbacks, `/run/secrets/` mounts, fail-closed readiness vs auth boundaries, stdlib `HEALTHCHECK`, and log secret redaction.

### Changed
- Tightened the Kotlin client presentation pattern in [`stacks/kotlin/client/presentation-mvi.md`](stacks/kotlin/client/presentation-mvi.md): one action path through `onScreenAction` and its handler, one event path through `onScreenEvent`, app-level events, lifecycle observers, shared `UiState`, and `<Feature>Navigation` naming; aligned the client index, architecture diagram and code sample.
- Updated [`shared/cicd/artifacts-and-supply-chain.md`](shared/cicd/artifacts-and-supply-chain.md) with `--read-only` image smoke checks, mirrored offline Trivy vulnerability DB verification, SPDX SBOM retention, and `VERSION == pyproject.toml` parity gates.
- Expanded [`stacks/ai/harness-architecture.md`](stacks/ai/harness-architecture.md) with production AI reasoner execution boundaries, untrusted-data prompt framing, and fail-closed `503` provider readiness rules.

## [1.0.0] - 2026-12-01

### Added
- Created the centralized `Mat-Agh/knowledge` repository to replace per-repo copied development handbooks.
- Authored repository philosophy ([PHILOSOPHY.md](PHILOSOPHY.md)), contribution guide ([CONTRIBUTING.md](CONTRIBUTING.md)), agent entrypoint ([AGENTS.md](AGENTS.md)), and stack router ([MAP.md](MAP.md)).
- Added repository contribution templates ([templates/](templates/README.md)) and portable AI skill authoring guides and templates ([skills/](skills/README.md)).
- Organized cross-cutting engineering foundations under [shared/](shared/README.md) (`principles`, `api`, `security`, `cicd`).
- Created all 10 stack domains under [stacks/](stacks/README.md):
  - Active/migrated: `product` (including 24 product/business templates and examples), `kotlin` (language, Gradle, KMP/Android/iOS Compose MVI client with Nav3/DTO/localization rules, Spring Boot backend with Clean Architecture/Outbox-Inbox/WebSocket/Storage/Coroutines/Cryptography), `javascript` (JS/TS + static web apps), `python` (`uv`/Hatchling/FastAPI/`pytest`), `rust` (CLI tooling), `ai` (agentic workflows, instructions, memory, safety, workspaces, skills/MCP, harness pattern), and `test` (testing philosophy & acceptance QA).
  - Scaffolds ready for earned knowledge: `business`, `design`, `php`.
