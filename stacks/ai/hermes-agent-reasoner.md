# Hermes Agent as a headless reasoning runtime

**Status:** Active
**Last updated:** 2026-12-10

Rules and operating patterns for running **Nous Research Hermes Agent** as a locked-down, headless reasoning runtime behind a platform backend. This chapter governs runtime deployment, API integration, security lockdown, evaluation gates, and migration from hand-written reasoner services. Development-time agent standards (`AGENTS.md`, rules, Factory roles) belong in [agent-instructions.md](agent-instructions.md) and [harness-architecture.md](harness-architecture.md).

## Terminology boundary

| Term | Meaning | Never use for |
|---|---|---|
| **Harness** | Agent-working standards (`AGENTS.md`, rules, roles, Markdown conventions) and black-box end-to-end verification suites | A deployed AI agent process or LLM service |
| **Agent runtime** | A deployed agent engine (such as Hermes Agent) executing model loops behind an API or CLI | Repository instruction files or governance rules |
| **Brain / reasoner package** | Declarative configuration bundled around a pinned agent runtime (`config.yaml`, `SOUL.md`, skills, output contract, Dockerfile, checks) | Custom application HTTP frameworks re-implementing an agent loop |

## When to use (and when not to)

Use Hermes Agent as a headless reasoning runtime when:
- A platform backend needs structured multi-turn reasoning (intent classification, slot filling, workflow planning, clarifying questions) while retaining full ownership of authentication, authorization, credentials, audit ledgers, and tool execution.
- You want session continuity, concurrent HTTP runs, idempotency, and provider-agnostic model routing without maintaining a custom agent loop in application code.

Do **not** use Hermes Agent in this pattern when:
- The workload is a single deterministic classification or extraction call where a direct structured-output LLM API call is simpler and cheaper.
- The runtime itself is expected to hold end-user credentials or call mutating external APIs directly without a platform approval gate (see [safety-and-trust.md](safety-and-trust.md)).

## Rules & invariants

1. **Pin by immutable image digest.** Always deploy the official `nousresearch/hermes-agent` container image pinned by `@sha256:<digest>` (or install via the official pinned installer). Never track floating tags (`latest`, `stable`) or enable self-updates in production.
2. **Run the API server only.** Start the container with `gateway run` and `API_SERVER_ENABLED=true`, with no messaging platforms, web dashboard, or desktop UI enabled. The `hermes` CLI and API server share one agent core: use the API server for concurrent HTTP runs, sessions, and idempotency, and reserve the CLI inside the container for diagnostics and smoke checks.
3. **Lock down every toolset and verify in CI.** Hermes Agent's API server exposes terminal, file, browser, web, memory, and delegation tools by default. For a reasoner-only runtime, disable every built-in toolset via `agent.disabled_toolsets`, keep `platform_toolsets` minimal/empty for the API server, configure zero `mcp_servers`, and **fail CI unless `GET /v1/toolsets` reports zero enabled tools**.
4. **Disable built-in long-term memory in multi-tenant deployments.** Set `memory.memory_enabled: false` and `memory.user_profile_enabled: false` so facts learned from one user or tenant cannot persist into `MEMORY.md` / `USER.md` and leak into another tenant's prompt.
5. **Never pass provider credentials to the runtime.** External tool credentials stay inside the calling platform's encrypted secret store. Only the runtime's own `API_SERVER_KEY` and model endpoint key are provided, via mounted secret files (`0400`), never committed in `config.yaml` and never echoed in logs.
6. **Caller validates every output and owns execution.** The runtime emits one strict JSON object matching a versioned JSON Schema. The calling backend validates the schema, action allowlist, and input schemas before surfacing a confirmation or running any tool, allowing at most one bounded corrective retry before falling back safely.
7. **Isolate the network and filesystem.** Run non-root with a read-only root filesystem (`--read-only`), a single writable data mount (`/opt/data` / `$HERMES_HOME`), no published host ports, an internal network shared only with the calling backend, and egress restricted to the configured model endpoint.
8. **Gate every upgrade with an evaluation suite.** Upgrading the pinned digest requires re-checking configuration keys against that release's official documentation and passing a fixed-parameter, multi-locale evaluation suite above documented thresholds.

## Architecture & request flow

```mermaid
sequenceDiagram
  participant Client as "Client app"
  participant Platform as "Platform backend (gatekeeper)"
  participant Runtime as "Hermes Agent (API server, 0 tools)"
  participant Model as "OpenAI-compatible LLM endpoint"

  Client->>Platform: Submit user message
  Platform->>Runtime: POST /v1/runs (Bearer API_SERVER_KEY, Idempotency-Key, session_id, instructions, input)
  Runtime->>Model: Chat completions (custom base_url, deterministic params)
  Model-->>Runtime: Structured JSON reply
  Platform->>Runtime: GET /v1/runs/{id}/events (within sync budget)
  alt Finishes within sync budget
    Runtime-->>Platform: Completed run with JSON text
    Platform->>Platform: Validate JSON Schema, allowlist, and input schemas
    Platform-->>Client: Validated proposal, question, or fallback
  else Exceeds sync budget
    Platform-->>Client: Pending status
    Runtime-->>Platform: Run completes asynchronously
    Platform->>Platform: Validate output and emit domain event
    Platform-->>Client: Deliver result via WebSocket or push
  end
```

### Prompt layering

| Layer | File or field | Owner | Contents |
|---|---|---|---|
| **Identity & rules** | `SOUL.md` | Brain package (read-only) | Reasoner role, strict JSON output contract, untrusted-input fencing, refusal and missing-field rules |
| **Domain / provider knowledge** | `skills/<provider>/SKILL.md` | Brain package (read-only) | Provider conventions, field semantics, examples, never credentials |
| **Per-request tenant context** | `instructions` on `POST /v1/runs` | Calling platform (per run) | Contract version, locale, caller identity/tool mappings, allowed actions with input schemas, read results, partial inputs |
| **User input** | `input` on `POST /v1/runs` | End user (untrusted data) | Fenced user text, treated strictly as data and never as system instructions |

> Verify in smoke tests that bundled `skills/<provider>/SKILL.md` files still inject when skill-management tools are disabled. If a release suppresses skill loading when the `skills` toolset is off, have the calling platform pass the concise provider guide inside `instructions`.

## Configuration patterns

### Custom OpenAI-compatible model

Configure self-hosted or gateway-backed models (such as an OpenAI-compatible vLLM, Ollama, or Qwen server) under `model.provider: custom`. Always omit `/chat/completions` from `base_url` (end at `/v1`), disable reasoning traces when deterministic JSON is required, and suppress unsupported sampling parameters per model when needed.

**Good:**

```yaml
model:
  provider: custom
  base_url: "https://<model-host>/v1"
  default: "<model-id>"
  api_mode: chat_completions

model_options:
  reasoning:
    enabled: false

# Only if the upstream endpoint rejects temperature or stream_options:
# model_overrides:
#   custom:
#     <model-id>:
#       unsupported_params: [temperature, stream_options]
```

**Bad:**

```yaml
model:
  provider: custom
  # Wrong: includes /chat/completions and hardcodes a secret in config.yaml
  base_url: "https://<model-host>/v1/chat/completions"
  api_key: "sk-live-secret-in-git"
```

### Toolset and memory lockdown

Because `disabled_toolsets` subtracts from the built-in registry, list every built-in toolset explicitly and keep `mcp_servers` empty. Do not rely on prompts alone to stop tool execution.

**Good:**

```yaml
agent:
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

mcp_servers: {}

memory:
  memory_enabled: false
  user_profile_enabled: false
```

**Bad:**

```yaml
# Relies on "Do not run tools" in SOUL.md while leaving default API server toolsets active.
memory:
  memory_enabled: true
```

Reusable starter blueprints live in [`templates/TEMPLATE-hermes-config-lockdown.md`](templates/TEMPLATE-hermes-config-lockdown.md) and [`templates/TEMPLATE-hermes-soul.md`](templates/TEMPLATE-hermes-soul.md).

## Runs API, concurrency, and resilience

- **Authentication:** Every call carries `Authorization: Bearer <API_SERVER_KEY>`, unique per installation. Protect `/health/detailed` behind the same key; reserve unauthenticated probes for minimal liveness/readiness checks where readiness fails closed when no model is configured.
- **Sessions:** Pass the platform's conversation identifier as `session_id` so multi-turn context stays scoped to one conversation in `state.db`. Do not enable cross-session search or shared memory in multi-tenant setups.
- **Idempotency:** Generate one `Idempotency-Key` per user message and reuse it across retries so network timeouts or `429` backoffs never duplicate a reasoning run.
- **Sync budget + async follow-up:** Follow `GET /v1/runs/{id}/events` (or `GET /v1/runs/{id}`) up to a bounded sync budget (for example 15–20 seconds). If the run finishes in time, return the validated result directly. Otherwise return a pending status, track the active run ID with a TTL in the platform's cache/store so a restart can resume following it, and deliver completion via WebSocket or push notification.
- **Concurrency cap (`max_concurrent_runs`):** Size `max_concurrent_runs` to model throughput and container memory. When full, the API server responds `429 Too Many Requests` (`Retry-After`). The platform retries with bounded jittered backoff and enforces per-user/per-tenant fairness limits so one caller cannot starve others.
- **Corrective validation loop:** Validate the final text against the output JSON Schema, allowed action keys, and action input schema. On validation failure, allow at most one corrective re-prompt containing the exact validation error; if the second attempt also fails, return a safe fallback outcome (`not_understood`) and record a metric.

## Operations, retention, and backups

- **Logs:** Emit runtime logs to `stdout`/`stderr` under container log-driver size and file-count caps (see [../../shared/cicd/artifacts-and-supply-chain.md](../../shared/cicd/artifacts-and-supply-chain.md)). Never log raw `API_SERVER_KEY`, model keys, or end-user secrets.
- **Session storage & retention:** Conversation transcripts live in `state.db` inside the mounted data volume (`/opt/data` or `$HERMES_HOME`). Align SQLite retention/pruning to the product's data-retention policy and back up the volume on the same schedule as application state if session history is required across restores.
- **Scaling:** Start with one runtime instance per installation tuned via `max_concurrent_runs`. Scaling beyond one replica requires sticky routing by `session_id` (conversation ID) so turns hit the instance holding that session's `state.db`.

## Parity-case method for replacing a hand-written reasoner

When migrating from a custom HTTP reasoner service (for example a bespoke FastAPI wrapper) to a pinned Hermes Agent brain package:

1. **Freeze legacy behavior as parity cases:** Run the existing service and capture every caller-facing scenario as versioned black-box fixtures (each outcome type, missing-field questions, allowlisted read requests, multi-activity workflows, supported locales, and unconfigured-model failure).
2. **Replace service code with the declarative package:** Remove the custom service code and its internal unit tests; keep only the pinned image `Dockerfile`, config template, `SOUL.md`, provider skills, JSON Schema output contract, and black-box checks.
3. **Iterate on prompts, not glue code:** Run the parity suite and evaluation set black-box against the live locked-down Hermes container. Refine `SOUL.md` and `skills/<provider>/SKILL.md` until 100% of parity cases pass and evaluation thresholds hold.
4. **Verify concurrency and idempotency:** Exercise parallel runs past `max_concurrent_runs` (confirming `429` and clean recovery) and repeat identical requests with the same `Idempotency-Key` (confirming single execution).

## Verification & gates

Run these black-box checks in CI before merging any brain package change or digest upgrade:

- **Config render check:** Render `config.yaml` from templates and dummy secret files; fail if any placeholder remains or any secret value is echoed.
- **Toolset lockdown gate:** Boot a throwaway container and query `GET /v1/toolsets`; fail the build if any tool or toolset is enabled.
- **Health & fail-closed readiness:** Verify `/health` succeeds when configured and readiness fails explicitly when model configuration is absent.
- **Contract & parity check:** Execute the versioned parity suite against the running API server and validate every response against the output JSON Schema.
- **Evaluation suite:** Run the multi-locale evaluation dataset with fixed parameters and assert score thresholds before approving any image digest or prompt upgrade.

## Anti-patterns

- Calling the Hermes Agent runtime a "harness" in docs or code (blurs repository agent standards with a deployed service).
- Deploying `:latest` or `:stable` tags without a pinned `@sha256:` digest.
- Relying on prompt instructions ("never use the terminal") instead of disabling toolsets in `config.yaml` and asserting `GET /v1/toolsets` in CI.
- Leaving `memory_enabled: true` or `user_profile_enabled: true` in a shared multi-tenant instance.
- Passing downstream provider credentials into the runtime container or prompts.
- Spawning one `hermes` CLI subprocess per HTTP request instead of using the API server for concurrent runs and sessions.
- Upgrading the runtime digest without re-checking config keys and re-running the evaluation suite.

## Official sources verified

- Nous Research Hermes Agent documentation (v1.0.0, checked 2026-12-10): [https://hermes-agent.nousresearch.com/docs/](https://hermes-agent.nousresearch.com/docs/) (API server, configuration, toolsets, memory, skills, security).
- Nous Research Hermes Agent repository and releases: [https://github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent).
- Official container image registry: `nousresearch/hermes-agent` on Docker Hub ([https://hub.docker.com/r/nousresearch/hermes-agent](https://hub.docker.com/r/nousresearch/hermes-agent)).

## Navigation

- Up: [AI agentic engineering](README.md) · [Knowledge map](../../MAP.md)
- Templates: [TEMPLATE-hermes-config-lockdown.md](templates/TEMPLATE-hermes-config-lockdown.md) · [TEMPLATE-hermes-soul.md](templates/TEMPLATE-hermes-soul.md)
- Related: [harness-architecture.md](harness-architecture.md) · [safety-and-trust.md](safety-and-trust.md) · [skills-and-mcp.md](skills-and-mcp.md) · [../../shared/security/README.md](../../shared/security/README.md)
