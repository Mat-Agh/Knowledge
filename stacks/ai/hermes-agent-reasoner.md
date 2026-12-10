# Hermes Agent as a headless reasoning runtime

**Status:** Active
**Last updated:** 2026-12-10

Rules and operating patterns for running **Nous Research Hermes Agent** as a locked-down, headless reasoning runtime behind a platform backend. This chapter governs runtime deployment, API integration, security lockdown, two-tier verification (fixture-backed pipeline checks vs live-model evaluation), and migration from hand-written reasoner services. Development-time agent standards (`AGENTS.md`, rules, Factory roles) belong in [agent-instructions.md](agent-instructions.md) and [harness-architecture.md](harness-architecture.md).

## Terminology boundary

| Term | Meaning | Never use for |
|---|---|---|
| **Harness** | Agent-working standards (`AGENTS.md`, rules, roles, Markdown conventions) and black-box end-to-end verification suites | A deployed AI agent process or LLM service |
| **Agent runtime** | A deployed agent engine (such as Hermes Agent) executing model loops behind an API or CLI | Repository instruction files or governance rules |
| **Brain / reasoner package** | Declarative configuration bundled around a pinned agent runtime (`config.yaml`, `SOUL.md`, provider guides, output contract, Dockerfile, checks) | Custom application HTTP frameworks re-implementing an agent loop |

## When to use (and when not to)

Use Hermes Agent as a headless reasoning runtime when:
- A platform backend needs structured multi-turn reasoning (intent classification, slot filling, workflow planning, clarifying questions) while retaining full ownership of authentication, authorization, credentials, audit ledgers, and tool execution.
- You want session continuity, concurrent HTTP runs, idempotency, and provider-agnostic model routing without maintaining a custom agent loop in application code.

Do **not** use Hermes Agent in this pattern when:
- The workload is a single deterministic classification or extraction call where a direct structured-output LLM API call is simpler and cheaper.
- The runtime itself is expected to hold end-user credentials or call mutating external APIs directly without a platform approval gate (see [safety-and-trust.md](safety-and-trust.md)).

## Rules & invariants

1. **Pin by immutable image digest.** Always deploy the official `nousresearch/hermes-agent` container image pinned by `@sha256:<digest>` (or install via the official pinned installer). Never track floating tags (`latest`, `stable`) or enable self-updates in production.
2. **Run the API server only.** Start the container with `hermes gateway run --no-supervise --external-supervisor` under container init (`--init`) with only `platforms.api_server.enabled: true` and zero messaging platforms, plugins, web dashboard, or desktop UI enabled. The `hermes` CLI and API server share one agent core: use the API server for concurrent HTTP runs, sessions, and idempotency, and reserve the CLI inside the container for diagnostics and smoke checks.
3. **Lock down every toolset and verify in CI.** Set `platform_toolsets.api_server: []` (an explicit empty list resolves to zero toolsets and skips the MCP merge in Hermes v1.0.0), set `mcp_servers: {}` and `plugins.enabled: []`, add `agent.disabled_toolsets: ["skills", "memory", "delegation"]` as a global backstop, disable auxiliary model callers (`auxiliary.title_generation.enabled: false`, `curator.enabled: false`, `fallback_providers: []`), and **fail CI unless `GET /v1/toolsets` reports zero enabled tools**.
4. **Disable built-in long-term memory in multi-tenant deployments.** Set `memory.memory_enabled: false`, `memory.user_profile_enabled: false`, and `memory.provider: ""` so facts learned from one user or tenant cannot persist into `MEMORY.md` / `USER.md` and leak into another tenant's prompt.
5. **Send provider guides in `instructions` on every run.** In Hermes v1.0.0, disabling the `skills` toolset causes the prompt builder to skip `skills.auto_load` even when `skills.external_dirs` or explicit skill names are configured. Keep canonical `skills/<provider>/SKILL.md` guides versioned in the reasoner package, and have the calling platform inject the trusted provider guide inside per-request `instructions` on every run.
6. **Never pass provider credentials to the runtime.** External tool credentials stay inside the calling platform's encrypted secret store. Only the runtime's own `API_SERVER_KEY` (at least 16 printable characters) and model endpoint key are rendered into `config.yaml` atomically (`0400`, `fsync`, rename) from mode-`0400` secret files, never shell-evaluated, never committed, and never echoed in logs.
7. **Caller validates every output and owns execution.** The runtime emits one strict JSON object matching a versioned JSON Schema. The calling backend validates the schema, action allowlist, and input schemas before surfacing a confirmation or running any tool, allowing at most one bounded corrective retry before falling back safely.
8. **Isolate the network, filesystem, and readiness.** Run non-root with `--read-only`, `--cap-drop ALL`, `--security-opt no-new-privileges`, `--tmpfs /tmp:rw,noexec,nosuid`, PID and memory limits, a single writable data volume (`/opt/data` / `$HERMES_HOME`), zero published host ports, an internal network shared only with the calling backend, and egress restricted to the model endpoint. Because Hermes `/health` is liveness-only, pair it with a model-aware readiness check that fails closed (`model_unconfigured`) when rendered config is missing.
9. **Separate fixture-backed pipeline checks from live-model evaluation.** Fixture-backed runs prove transport, lockdown, concurrency, and idempotency without model variance; live-model evaluation proves real prompt and model accuracy. Never treat fixture-backed pass rates as live-model scores, and gate every image digest or prompt upgrade on live evaluation thresholds.

## Architecture & request flow

```mermaid
sequenceDiagram
  participant Client as "Client app"
  participant Platform as "Platform backend (gatekeeper)"
  participant Runtime as "Hermes Agent (API server, 0 tools)"
  participant Model as "OpenAI-compatible LLM endpoint"

  Client->>Platform: Submit user message
  Platform->>Runtime: POST /v1/runs (Bearer key, Idempotency-Key, session_id, instructions + provider guide, input)
  Runtime-->>Platform: 202 Accepted (run_id; replayed=true on identical retry)
  Runtime->>Model: Chat completions (custom base_url, temperature 0, thinking off, 0 tools)
  Model-->>Runtime: Structured JSON reply
  Platform->>Runtime: Poll or stream GET /v1/runs/{id}/events (within sync budget)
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
| **Domain / provider guide** | `skills/<provider>/SKILL.md` sent via `instructions` | Brain package (source) -> Platform (injected per run) | Provider conventions, field semantics, examples, never credentials; injected in `instructions` because Hermes v1.0.0 skips `skills.auto_load` when skill tools are disabled |
| **Per-request tenant context** | `instructions` on `POST /v1/runs` | Calling platform (per run) | Contract version, locale, caller identity/tool mappings, allowed actions with input schemas, read results, partial inputs, workflow permission flag |
| **User input** | `input` on `POST /v1/runs` | End user (untrusted data) | Fenced user text, treated strictly as data and never as system instructions |

## Configuration patterns

### Custom OpenAI-compatible model and lockdown

Hermes accepts JSON as valid YAML for `config.yaml`, which lets a config renderer validate and write rendered files atomically without YAML indentation pitfalls. Configure self-hosted or gateway-backed models under `model.provider: custom` with `api_mode: chat_completions`, end `base_url` at `/v1` (never `/chat/completions`), set `agent.reasoning_effort: "none"`, and pass `extra_body` (`temperature: 0`, `enable_thinking: false`, `chat_template_kwargs: { enable_thinking: false }`) on the custom provider block so OpenAI-compatible servers disable thinking traces deterministically.

**Good:**

```yaml
model:
  provider: custom
  base_url: "https://<model-host>/v1"
  default: "<model-id>"
  api_mode: chat_completions

providers:
  custom-model:
    api: "https://<model-host>/v1"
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
    model_name: "<model-id>"

platform_toolsets:
  api_server: []

mcp_servers: {}
plugins:
  enabled: []

agent:
  disabled_toolsets: [skills, memory, delegation]
  reasoning_effort: none

memory:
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
  retention_days: 30

gateway:
  api_server:
    max_concurrent_runs: 10
```

**Bad:**

```yaml
model:
  provider: custom
  # Wrong: appends /chat/completions, hardcodes a secret in Git, leaves tools and memory active
  base_url: "https://<model-host>/v1/chat/completions"
  api_key: "sk-live-secret-in-git"
memory:
  memory_enabled: true
```

Reusable starter blueprints live in [`templates/TEMPLATE-hermes-config-lockdown.md`](templates/TEMPLATE-hermes-config-lockdown.md) and [`templates/TEMPLATE-hermes-soul.md`](templates/TEMPLATE-hermes-soul.md).

## Runs API, concurrency, and resilience

- **Authentication:** Every call carries `Authorization: Bearer <API_SERVER_KEY>`, unique per installation (`>= 16` printable ASCII characters). Protect `/health/detailed` behind the same key; `/health` is liveness-only and must be paired with a model-config readiness check.
- **Run lifecycle:** `POST /v1/runs` returns `202 Accepted` with a run ID. Runs transition through `queued` -> `running` (or waiting for approval) -> optional `stopping` -> terminal (`completed`, `failed`, or `cancelled`). In Hermes v1.0.0, terminal in-memory status is kept for 3,600 s and orphan stream buffers for 300 s.
- **Sessions:** Pass the platform's conversation identifier as `session_id` so multi-turn context stays scoped to one conversation in `state.db`. Do not enable cross-session search or shared memory in multi-tenant setups.
- **Idempotency:** Generate one `Idempotency-Key` per user message and reuse it across retries. Durable idempotency records are retained for 24 hours after their last update: an identical replay returns `202` with the same run ID and `replayed=true`, while a changed payload with the same key returns `409 Conflict`.
- **Sync budget + async follow-up:** Follow `GET /v1/runs/{id}/events` (or `GET /v1/runs/{id}`) up to a bounded sync budget (for example 15–20 seconds). If the run finishes in time, return the validated result directly. Otherwise return a pending status, track the active run ID with a TTL in the platform's cache/store so a restart can resume following it, and deliver completion via WebSocket or push notification. On caller timeout, issue a bounded best-effort cancel request for the run ID.
- **Concurrency cap (`gateway.api_server.max_concurrent_runs`):** Default is 10; size to model throughput and container memory. Excess admissions return `429 Too Many Requests` with `Retry-After`. The platform retries with bounded jittered backoff and enforces per-user/per-tenant fairness limits so one caller cannot starve others.
- **Corrective validation loop:** Validate the final text against the output JSON Schema, allowed action keys, and action input schema. On validation failure, allow at most one corrective re-prompt containing the exact validation error; if the second attempt also fails, return a safe fallback outcome (`not_understood`) and record a metric.

## Operations, retention, and backups

- **Logs:** Emit runtime logs to `stdout`/`stderr` under container log-driver size and file-count caps (see [../../shared/cicd/artifacts-and-supply-chain.md](../../shared/cicd/artifacts-and-supply-chain.md)). Never log raw `API_SERVER_KEY`, model keys, or end-user secrets.
- **Session storage & retention (`state.db`):** Conversation transcripts live in `state.db` under `$HERMES_HOME` (`/opt/data`). `sessions.auto_prune` defaults to `false` (and `sessions.retention_days` to `90`); set both explicitly. **Open-session caveat:** Hermes's built-in sweep deletes eligible *ended* sessions, whereas stale *open* API sessions are closed first and then wait a second retention window before deletion. If a strict single-window deletion deadline is required for open sessions, trigger an explicit session-close or lifecycle sweep from the platform.
- **Scaling:** Start with one runtime instance per installation tuned via `gateway.api_server.max_concurrent_runs`. Scaling beyond one replica requires sticky routing by `session_id` (conversation ID) so turns hit the instance holding that session's `state.db`.

## Parity-case method for replacing a hand-written reasoner

When migrating from a custom HTTP reasoner service (for example a bespoke FastAPI wrapper) to a pinned Hermes Agent reasoner package:

1. **Freeze legacy behavior as parity cases:** Run the existing service and capture every caller-facing scenario as versioned black-box fixtures (each outcome type, missing-field questions, allowlisted read requests, multi-activity workflows, supported locales, and unconfigured-model failure).
2. **Replace service code with the declarative package:** Remove the custom service code and its internal unit tests; keep only the pinned image `Dockerfile`, config template, `SOUL.md`, provider guides, JSON Schema output contract, and black-box checks.
3. **Verify the pipeline with a local model fixture first (Tier 1):** Boot the real containerized Hermes gateway against a local deterministic model fixture in an isolated network. Assert zero enabled toolsets, outbound model payload fields (`temperature: 0`, thinking disabled, zero tools), schema conformance, provider-guide delivery via `instructions`, concurrency `429` + `Retry-After`, idempotent replay (`202`, `replayed=true`), and timeout interruption.
4. **Run live-model preflight and evaluation before release (Tier 2):** Run a minimal completion preflight against the real upstream model endpoint; only after preflight returns a valid completion, run the parity suite and multi-locale evaluation set (including prompt-injection resilience and long-context cases) against the live model and iterate on `SOUL.md` and provider guides until thresholds hold. If the live model is unreachable, record live scores as **pending** — never report fixture-backed pipeline checks as live evaluation scores.

## Verification & gates

Run these black-box checks in CI and before any image digest or prompt upgrade:

- **Config render check:** Render `config.yaml` atomically (`0400`) from templates and dummy secret files; fail if placeholders remain, URLs are malformed, credentials are weak, or any secret value is printed.
- **Toolset lockdown gate:** Boot a throwaway container and query `GET /v1/toolsets`; fail the build if any tool or toolset is enabled.
- **Health & fail-closed readiness:** Verify `/health` succeeds when configured and readiness fails explicitly (`model_unconfigured`) when rendered model config is absent.
- **Tier 1 — Fixture-backed pipeline check:** Run parity, evaluation, concurrency (`429`), idempotency (`replayed=true`), and deadline cancellation against the real containerized gateway + local model fixture to verify transport and contract wiring in CI.
- **Tier 2 — Live-model evaluation gate:** After a live completion preflight succeeds, execute the parity and multi-locale evaluation suites against the target live model and assert score thresholds before approving a release or digest upgrade.

## Anti-patterns

- Calling the Hermes Agent runtime a "harness" in docs or code (blurs repository agent standards with a deployed service).
- Deploying `:latest` or `:stable` tags without a pinned `@sha256:` digest.
- Relying on prompt instructions ("never use the terminal") instead of `platform_toolsets.api_server: []`, `agent.disabled_toolsets`, `mcp_servers: {}`, and asserting `GET /v1/toolsets` in CI.
- Assuming `skills.auto_load` injects bundled provider guides while skill tools are disabled (Hermes v1.0.0 skips auto-load; send the guide in `instructions`).
- Leaving `memory_enabled: true`, `user_profile_enabled: true`, `auxiliary.title_generation.enabled: true`, or `curator.enabled: true` in a locked-down multi-tenant deployment.
- Reporting fixture-backed pipeline pass counts as live-model evaluation scores.
- Treating Hermes `/health` as model-aware readiness without checking that rendered model configuration exists.
- Assuming `sessions.auto_prune` deletes stale open API sessions within one retention window without explicit session closure.
- Passing downstream provider credentials into the runtime container or prompts, or shell-evaluating `.env` files containing credentials.
- Spawning one `hermes` CLI subprocess per HTTP request instead of using the API server for concurrent runs and sessions.

## Official sources verified

- Nous Research Hermes Agent v1.0.0 documentation and source (checked 2026-12-10): [https://hermes-agent.nousresearch.com/docs/](https://hermes-agent.nousresearch.com/docs/) and [https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0) (`tools/toolsets.py`, `agent/system_prompt.py`, `gateway/platforms/api_server.py`, `gateway/platforms/api_server_run_idempotency.py`, `hermes_cli/config_defaults.py`, `hermes_cli/runtime_provider_custom.py`, `agent/transports/chat_completions.py`).
- Official container image registry: `nousresearch/hermes-agent` on Docker Hub ([https://hub.docker.com/r/nousresearch/hermes-agent](https://hub.docker.com/r/nousresearch/hermes-agent)).

## Navigation

- Up: [AI agentic engineering](README.md) · [Knowledge map](../../MAP.md)
- Templates: [TEMPLATE-hermes-config-lockdown.md](templates/TEMPLATE-hermes-config-lockdown.md) · [TEMPLATE-hermes-soul.md](templates/TEMPLATE-hermes-soul.md)
- Related: [harness-architecture.md](harness-architecture.md) · [safety-and-trust.md](safety-and-trust.md) · [skills-and-mcp.md](skills-and-mcp.md) · [../../shared/security/README.md](../../shared/security/README.md)
