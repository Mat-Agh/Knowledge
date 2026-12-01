# Python packaging, environments, and HTTP services

**Status:** Active
**Last updated:** 2026-12-01

Conventions distilled from Python 3.12+ deployable services and libraries managed with `uv` and `pyproject.toml`.

## Environment and packaging

- Pin the Python baseline (Python 3.12+) in `pyproject.toml` and `.python-version`.
- Use `uv` for virtual environments and deterministic package installation; avoid global `pip install`.
- Build packages from `pyproject.toml` (for example with `hatchling`) and separate optional dependency groups cleanly:
  - core runtime dependencies (`pydantic` models/validation);
  - `server` extra (`fastapi`, `uvicorn`) for HTTP deployables;
  - `dev` extra (`pytest`, `httpx`, `ruff`) for verification.

## HTTP service baseline

- Keep request/response contracts typed with Pydantic models and fail closed on missing required secrets or environment variables at startup.
- Keep unauthenticated endpoints limited to health checks (`GET /health`); protect internal service routes with explicit authentication headers (for example `X-Internal-Secret` or mTLS) verified in constant time.
- Separate stateless reasoning/compute packages from durable product databases and user credentials.

## Testing and verification

- Tests live under `tests/` and run with a single test runner (`uv run pytest`). Do not add a second test runner.
- Test HTTP endpoints in-process using `httpx` / FastAPI `TestClient` with deterministic test doubles for external model or API calls.
- Lint and format with `ruff check` and `ruff format --check` when configured.

## Language boundary in polyglot workspaces

- In workspaces that standardize kept CLI/build helpers on Rust, keep Python reserved for Python services, ML/AI packages, and their `pytest` suites — never add parallel Python pipeline scripts alongside Rust tooling.

## Navigation

- Up: [Python stack](README.md) · [Stacks](../README.md)
- Related: [Test stack](../test/README.md) · [AI harness architecture](../ai/harness-architecture.md)
