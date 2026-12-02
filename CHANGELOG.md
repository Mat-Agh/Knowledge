# Changelog

All notable changes to this knowledge repository are documented in this file.

## [1.1.0] - 2026-12-02

### Added
- Added [`stacks/python/containers-and-runtime.md`](stacks/python/containers-and-runtime.md) covering multi-stage `uv` container images, non-root `--read-only` execution with writable volumes/seed fallbacks, `/run/secrets/` mounts, fail-closed readiness vs auth boundaries, stdlib `HEALTHCHECK`, and log secret redaction.

### Changed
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
