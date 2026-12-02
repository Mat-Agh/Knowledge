# Python

**Status:** Active (growing)
**Last updated:** 2026-12-01

Python service, package, dependency management (`uv` + `pyproject.toml`), testing (`pytest`), and runtime practices.

## Contents

| Document / Folder | Status | Covers |
|---|---|---|
| [packaging-and-uv.md](packaging-and-uv.md) | Active | `pyproject.toml`, Hatchling builds, `uv` environments, FastAPI/Pydantic/Uvicorn runtime, `pytest` + `httpx` |
| [containers-and-runtime.md](containers-and-runtime.md) | Active | Multi-stage `uv` Dockerfiles, non-root `--read-only` runtime, `/run/secrets/` fallback, log redaction |
| [`frameworks/`](frameworks/README.md) | Scaffold | FastAPI/service architecture patterns as they grow |
| [`testing/`](testing/README.md) | Scaffold | `pytest`, async fixtures, HTTP client tests |
| [`security/`](security/README.md) | Scaffold | Dependency pinning, secret handling, internal service auth |
| [`templates/`](templates/README.md) | Active | Templates for Python package and service guides |

## Related shared foundations

- [Engineering principles](../../shared/principles/README.md) · [API conventions](../../shared/api/README.md) · [Security](../../shared/security/README.md) · [CI/CD](../../shared/cicd/README.md)
- [AI stack](../ai/README.md) — Python AI harness services

## Navigation

- Up: [Stacks](../README.md) · [Knowledge home](../../README.md)
- Router: [MAP.md](../../MAP.md)
