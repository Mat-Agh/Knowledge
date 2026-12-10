# AI stack templates

**Status:** Active
**Last updated:** 2026-12-10

Reusable templates for agent roles, scoped repository instruction rules, black-box harness contracts, and headless Hermes Agent reasoner lockdown configs.

| Template | Purpose | Target use |
|---|---|---|
| [TEMPLATE-agent-role.md](TEMPLATE-agent-role.md) | Define an autonomous agent role (inputs, allowed actions, done criteria) | `.claude/agents/`, `.cursor/agents/`, or docs |
| [TEMPLATE-agent-rule.md](TEMPLATE-agent-rule.md) | Author concise, glob-scoped workspace rules for AI coding assistants | `.claude/rules/`, `.cursor/rules/`, `AGENTS.md` |
| [TEMPLATE-harness-contract.md](TEMPLATE-harness-contract.md) | Document an integration harness package boundary, scenarios, and runbook | `docs/architecture/` in a harness repo |
| [TEMPLATE-hermes-config-lockdown.md](TEMPLATE-hermes-config-lockdown.md) | Locked-down `config.yaml` and runtime `.env` blueprint for headless Hermes Agent | `hermes/config.yaml` in a brain/reasoner package |
| [TEMPLATE-hermes-soul.md](TEMPLATE-hermes-soul.md) | Static `SOUL.md` reasoner identity, JSON contract, and prompt-injection boundary | `hermes/SOUL.md` in a brain/reasoner package |

## Navigation

- Up: [AI stack](../README.md)
- Root templates: [templates/](../../../templates/README.md)
