# Templates

**Status:** Active
**Last updated:** 2026-12-01

Blueprints for contributing knowledge documents, stacks, skills, and checklists to this repository, plus links to stack-specific template libraries.

Never start a new document from a blank page. Copy the matching template, rename it, fill every relevant section, and delete template `<!-- ... -->` hints before committing.

## Repository contribution templates

| Template | Use for | Destination |
|---|---|---|
| [Knowledge doc](TEMPLATE-knowledge-doc.md) | Language, framework, architecture, or domain chapter | `stacks/<stack>/` or `shared/<area>/` |
| [Stack README](TEMPLATE-stack-readme.md) | Top-level index for a stack | `stacks/<stack>/README.md` |
| [Folder README](TEMPLATE-folder-readme.md) | Index of any subfolder | `<folder>/README.md` |
| [Guide](TEMPLATE-guide.md) | Step-by-step workflow, onboarding, or setup guide | `stacks/<stack>/` or `shared/` |
| [Checklist](TEMPLATE-checklist.md) | Review, acceptance, or operational verification list | `stacks/<stack>/` or `shared/` |
| [Skill](TEMPLATE-skill.md) | Portable AI agent skill (`SKILL.md`) | `skills/<skill-name>/SKILL.md` |
| [Meta-template](TEMPLATE-template.md) | Authoring a new `TEMPLATE-*.md` file | `templates/` or `stacks/<stack>/templates/` |

## Stack-specific template sets

| Stack | Templates index | Includes |
|---|---|---|
| Product | [`stacks/product/templates/`](../stacks/product/templates/README.md) | 24 product, PRD, feature, scenario, provider, ADR, sprint, and lab templates + examples |
| Business | [`stacks/business/templates/`](../stacks/business/templates/README.md) | Business decisions, industry packages, backlog, open questions, market profiles |
| Design | [`stacks/design/templates/`](../stacks/design/templates/README.md) | UX specs, screen blueprints, design tokens, component specs, prototypes |
| Test | [`stacks/test/templates/`](../stacks/test/templates/README.md) | Test plans, scenario matrices, acceptance test checklists, bug repros |
| Kotlin | [`stacks/kotlin/templates/`](../stacks/kotlin/templates/README.md) | Kotlin stack chapter and module README templates |
| PHP | [`stacks/php/templates/`](../stacks/php/templates/README.md) | PHP stack guide and service/package templates |
| JavaScript | [`stacks/javascript/templates/`](../stacks/javascript/templates/README.md) | JS/TS guide and web app architecture templates |
| Python | [`stacks/python/templates/`](../stacks/python/templates/README.md) | Python package and service guide templates |
| Rust | [`stacks/rust/templates/`](../stacks/rust/templates/README.md) | Rust CLI and crate guide templates |
| AI | [`stacks/ai/templates/`](../stacks/ai/templates/README.md) | Agent role, rule mirror, and harness contract templates |

## Navigation

- Up: [README](../README.md)
- How to write templates and docs: [CONTRIBUTING.md](../CONTRIBUTING.md)
- Skill authoring guide: [HOW_TO_WRITE_SKILLS.md](../skills/HOW_TO_WRITE_SKILLS.md)
