# Containerized Python runtime and secrets hygiene

**Status:** Active
**Last updated:** 2026-12-02

Conventions for packaging Python FastAPI / ASGI services into hardened containers that pass strict read-only rootfs and secret-handling checks.

## Multi-stage `uv` container image

Keep build tools (`uv`, `pip`, compilers) out of the production runtime image:

```dockerfile
FROM python:3.12-slim AS builder
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 UV_LINK_MODE=copy UV_PYTHON_DOWNLOADS=never
WORKDIR /app
RUN pip install --no-cache-dir "uv>=0.5,<1"
COPY pyproject.toml uv.lock README.md ./
COPY <package> ./<package>
RUN uv sync --frozen --no-dev --extra server --no-editable --python /usr/local/bin/python3

FROM python:3.12-slim AS runtime
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 PATH="/app/.venv/bin:$PATH"
WORKDIR /app
COPY --from=builder /app/.venv /app/.venv
RUN groupadd --system app && useradd --system --gid app app \
    && mkdir -p /data && chown -R app:app /data
USER app
HEALTHCHECK --interval=10s --timeout=3s --start-period=15s --retries=3 \
    CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/health', timeout=2)"]
```

- Always use stdlib `urllib.request` in container `HEALTHCHECK` so the runtime image needs neither `curl` nor `wget`.
- Never bake `.env` files, private keys, or provider tokens into image layers (`COPY .` only after `.dockerignore` excludes secrets, tests, `.venv`, and VCS metadata).

## Read-only rootfs & seed data fallback

Production containers should run cleanly with `docker run --read-only`:
- Mount persistent mutable state explicitly under dedicated `/data/...` volumes with ownership matching the non-root UID/GID.
- Ship immutable default seeds/prompts inside the image (for example `/app/seed/`) and fall back read-only when the writable mount cannot be seeded or initialized.

## Secrets & log redaction

- Support environment variables AND file-mounted Compose/Kubernetes secrets under `/run/secrets/<SECRET_NAME>` (mode `0400`), treating empty string values as unset so file mounts apply reliably.
- Fail closed (`401` on missing/invalid internal auth headers, `503` on unconfigured external model providers) while keeping `GET /health` secret-free for readiness checks.
- Attach a `logging.Filter` (or `SecretRedactionFilter`) to root handlers that redacts configured secret values, `Bearer ...` headers, and query parameters (`token`, `secret`, `key`, `password`) before emission.

## Release parity checks

- Fail CI if the repository `VERSION` file diverges from `[project].version` in `pyproject.toml`.
- Verify every container image with a `--read-only` smoke test probing unauthenticated `/health`, fail-closed `401` on protected endpoints without credentials, and one authenticated probe before publishing or signing.

## Navigation

- Up: [Python stack](README.md) · [Shared security](../../shared/security/README.md) · [Artifacts & supply chain](../../shared/cicd/artifacts-and-supply-chain.md)
