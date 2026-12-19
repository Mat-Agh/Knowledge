# AI agentic engineering

**Status:** Active
**Last updated:** 2026-12-19

Stack engineering knowledge for AI-assisted software delivery, autonomous worker lanes, agent instruction layering, repository memory, safety boundaries, skills/MCP tooling, harness standards, and headless agent runtimes.

## Shared foundations

- [Engineering principles](../../shared/principles/README.md)
- [Documentation discipline](../../shared/principles/documentation.md)
- [Evidence and definition of done](../../shared/principles/evidence-and-done.md)
- [CI/CD & GitFlow](../../shared/cicd/README.md)
- [Repository skill authoring guide](../../skills/HOW_TO_WRITE_SKILLS.md)

## Chapters

| Topic | Document | Scope |
|---|---|---|
| Agent instructions | [agent-instructions.md](agent-instructions.md) | `AGENTS.md`, `CLAUDE.md`, rule scoping, keeping instructions concise and non-conflicting |
| Factory workflow | [factory-workflow.md](factory-workflow.md) | Coordinator/worker roles, sprint lanes, review gates, escalation rules |
| Knowledge & memory | [knowledge-and-memory.md](knowledge-and-memory.md) | Separating repo state from external stack handbooks, `CURRENT_STATE.md`, logs |
| Multi-repo workspaces | [multi-repo-workspaces.md](multi-repo-workspaces.md) | Super-repos, submodules, worktrees, cross-repo integration contracts |
| Safety and trust | [safety-and-trust.md](safety-and-trust.md) | Least privilege, secret isolation, prompt injection defense, deterministic verification |
| Skills & MCP | [skills-and-mcp.md](skills-and-mcp.md) | Designing agent skills, MCP servers/clients, deterministic tool schemas |
| Harness architecture | [harness-architecture.md](harness-architecture.md) | Harness standards, black-box verification suites, and runtime-neutral reasoner-only boundaries |
| Hermes Agent reasoner | [hermes-agent-reasoner.md](hermes-agent-reasoner.md) | Running Nous Research Hermes Agent headless as a locked-down reasoning runtime behind a platform |
| AI usage rush hours | [usage-rush-hours.md](usage-rush-hours.md) | When Claude, Gemini (Antigravity), Grok Build and ChatGPT/Codex limits drain fastest; interactive timetable in [usage-rush-hours.html](usage-rush-hours.html) |
| Templates | [templates/README.md](templates/README.md) | Templates for agent roles, workspace rules, harness contracts, and Hermes Agent lockdown configs |

## Navigation

- Up: [Stacks](../README.md) · [Knowledge map](../../MAP.md)
- Related: [Python stack](../python/README.md) · [Product stack](../product/README.md)
