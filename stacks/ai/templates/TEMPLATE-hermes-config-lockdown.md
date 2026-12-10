# Template: Hermes Agent headless reasoner lockdown config

> **Use for:** Bootstrapping a locked-down `config.yaml` template and runtime `.env` contract for Nous Research Hermes Agent running headless behind a platform backend.
> **Destination:** `hermes/config.yaml` (or rendered from `hermes/config.template.yaml`) in the brain/reasoner package repository.
> **Guide:** [Hermes Agent as a headless reasoning runtime](../hermes-agent-reasoner.md).

Replace every `<placeholder>` via your config renderer or installer. Never commit real keys or endpoints.

## `config.yaml` template

```yaml
# Hermes Agent — headless reasoner-only lockdown configuration.
# Rendered at deploy time; secrets are supplied via environment/secret files, never here.

model:
  provider: custom
  # End at /v1 — never append /chat/completions.
  base_url: "<model-base-url-ending-in-v1>"
  default: "<model-id>"
  api_mode: chat_completions

model_options:
  reasoning:
    enabled: false

# Uncomment if the upstream OpenAI-compatible server rejects specific parameters:
# model_overrides:
#   custom:
#     <model-id>:
#       unsupported_params: [temperature, stream_options]

agent:
  # Subtract every built-in toolset so the runtime cannot execute commands,
  # touch files, browse, delegate, or persist cross-tenant memory.
  disabled_toolsets:
    - terminal
    - file
    - web
    - browser
    - vision
    - image_generation
    - tts
    - memory
    - skills
    - delegation
    - cronjob
    - todo
    - session_search
    - code_execution

platform_toolsets:
  api_server: []

# No external MCP servers — the calling platform owns all tool execution.
mcp_servers: {}

memory:
  # Required off for multi-tenant deployments to prevent cross-user leakage.
  memory_enabled: false
  user_profile_enabled: false

api_server:
  max_concurrent_runs: <max-concurrent-runs>
```

## Runtime environment contract (`.env` / secret mounts)

Provide secrets from mode-`0400` files or the host secret store; never bake them into the image or commit them to Git.

```env
# Enable only the HTTP API server (no messaging platforms or UI).
API_SERVER_ENABLED=true
API_SERVER_HOST=0.0.0.0
API_SERVER_PORT=<internal-port>
API_SERVER_KEY=<unique-per-install-bearer-key>

# Custom model credentials (injected from secret file / installer).
OPENAI_API_KEY=<model-endpoint-api-key>
```

## Container hardening checklist

- [ ] Base image is `nousresearch/hermes-agent@sha256:<pinned-digest>` (no `:latest` or `:stable`)
- [ ] Container command is `["gateway", "run"]` with no messaging tokens set
- [ ] Non-root user (`HERMES_UID` / `HERMES_GID`), `--read-only` root filesystem, writable mount only on `/opt/data` (or `$HERMES_HOME`)
- [ ] Internal network shared only with the calling backend; zero published host ports; egress limited to `<model-host>`
- [ ] CI smoke check asserts `GET /v1/toolsets` returns zero enabled tools

## Navigation

- Up: [AI stack templates](README.md) · [AI stack](../README.md)
- Guide: [hermes-agent-reasoner.md](../hermes-agent-reasoner.md)
