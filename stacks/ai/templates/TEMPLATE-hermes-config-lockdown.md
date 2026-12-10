# Template: Hermes Agent headless reasoner lockdown config

> **Use for:** Bootstrapping a locked-down `config.yaml` template and runtime credential contract for Nous Research Hermes Agent (v1.0.0+) running headless behind a platform backend.
> **Destination:** `hermes/config.yaml` (rendered atomically at deploy/start time with mode `0400`) in the brain/reasoner package repository.
> **Guide:** [Hermes Agent as a headless reasoning runtime](../hermes-agent-reasoner.md).

Replace every `<placeholder>` via your config renderer or installer. Never commit real keys or endpoints, and never shell-evaluate `.env` files when rendering.

## `config.yaml` template (JSON-compatible YAML)

```yaml
# Hermes Agent — headless reasoner-only lockdown configuration.
# Rendered atomically to mode 0400 at runtime; never commit real keys.

model:
  provider: custom
  # End at /v1 — never append /chat/completions.
  base_url: "<model-base-url-ending-in-v1>"
  default: "<model-id>"
  api_key: "<rendered-from-model-key-file>"
  api_mode: chat_completions

providers:
  custom-model:
    api: "<model-base-url-ending-in-v1>"
    transport: chat_completions
    discover_models: false
    extra_body:
      temperature: 0
      enable_thinking: false
      chat_template_kwargs:
        enable_thinking: false

platforms:
  api_server:
    enabled: true
    host: "0.0.0.0"
    port: 8642
    # Unique per-install bearer key (>= 16 printable ASCII chars), rendered from secret file.
    key: "<rendered-from-api-server-key-file>"
    model_name: "<model-id>"

# Explicit empty list resolves to zero toolsets and skips MCP merge in Hermes v1.0.0.
platform_toolsets:
  api_server: []

mcp_servers: {}
plugins:
  enabled: []

# Bundled guides stay discoverable in the package; inject the active provider guide
# via per-request `instructions` because Hermes v1.0.0 skips skills.auto_load when
# skill tools are disabled.
skills:
  external_dirs:
    - "/opt/<package>/skills"

agent:
  disabled_toolsets:
    - skills
    - memory
    - delegation
  reasoning_effort: none

memory:
  # Required off for multi-tenant deployments to prevent cross-user leakage.
  memory_enabled: false
  user_profile_enabled: false
  provider: ""

auxiliary:
  title_generation:
    enabled: false
curator:
  enabled: false
fallback_providers: []

sessions:
  auto_prune: true
  retention_days: <retention-days>

gateway:
  api_server:
    max_concurrent_runs: <max-concurrent-runs>
```

## Runtime credential inputs (rendered into `config.yaml`, never committed)

Store credential files with mode `0400` in the host secret store (or ignored local development sample path). Read them directly as plain text without shell evaluation and never print values:

| Input | Purpose | Format |
|---|---|---|
| `<model-env-file>` | Model endpoint URL (`<PREFIX>_MODEL_BASE_URL`) and model ID (`<PREFIX>_MODEL_NAME`) | Key=value env file (parsed without shell exec) |
| `<model-key-file>` | Upstream model bearer key (`model.api_key`) | Single-line printable ASCII secret, mode `0400` |
| `<api-key-file>` | Unique per-install gateway key (`platforms.api_server.key`) | Random secret (`>= 16` printable ASCII chars, e.g. 32 random hex bytes), mode `0400` |

## Container hardening checklist

- [ ] Base image is `nousresearch/hermes-agent@sha256:<pinned-digest>` (no `:latest` or `:stable`)
- [ ] Entrypoint runs `hermes gateway run --no-supervise --external-supervisor` under `--init` with no messaging credentials set
- [ ] Non-root user (`HOME=/opt/data`, `HERMES_HOME=/opt/data`, `HERMES_WRITE_SAFE_ROOT=/opt/data`), `--read-only`, `--cap-drop ALL`, `--security-opt no-new-privileges`, `--tmpfs /tmp:rw,noexec,nosuid`, `--pids-limit`, `--memory`
- [ ] Healthcheck fails closed (`model_unconfigured`) if rendered `/opt/data/config.yaml` is missing before probing `http://127.0.0.1:8642/health`
- [ ] Internal network shared only with the calling backend; zero published host ports; egress limited to `<model-host>`
- [ ] CI smoke check asserts `GET /v1/toolsets` returns zero enabled tools

## Navigation

- Up: [AI stack templates](README.md) · [AI stack](../README.md)
- Guide: [hermes-agent-reasoner.md](../hermes-agent-reasoner.md)
