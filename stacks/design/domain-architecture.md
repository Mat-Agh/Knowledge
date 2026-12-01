# Design domain architecture

**Status:** Scaffold
**Last updated:** 2026-12-01

How a repository's `design/` domain structures visual and experiential contracts alongside `product/` and `business/`.

## Ownership boundary

- **Design owns:** brand identity, design tokens (color, typography, spacing, radius, elevation, motion), shared component contracts, screen blueprints, state flows, microcopy/i18n keys, and Figma exports.
- **Design never owns:** unapproved product behavior, business entitlements, or runtime application code. Where Design and Product disagree, open a question or ADR — never invent product scope in a screen file.

## Folder layout

```text
design/
├── README.md          Domain router and reading order
├── AGENTS.md          Domain-specific agent rules
├── brand/             Brand identity, logos, visual voice
├── design-language/   Color, typography, spacing, theme tokens (light + dark)
├── components/        Atomic component dictionary and interaction states
├── screens/           Screen blueprints and responsive/state contracts
├── figma/             Page plans and exported visual frames
├── i18n/              Copy guidelines and localization keys (including RTL)
├── decisions/         Design decisions (DD-NNN)
├── meetings/          Design review notes
└── lab/               Exploratory concepts and prototypes (never binding)
```

## Universal UX state & theme baseline

Every interactive screen blueprint should explicitly cover:
- **States:** `loading`, `empty`, `ready`, `error` (with recovery), `offline`, `unauthorized` / `forbidden`, and destructive confirmations.
- **Themes & locales:** Paired `light` and `dark` tokens, plus `LTR` and `RTL` mirror behavior whenever the product targets bidirectional locales.

## Navigation

- Up: [Design stack](README.md)
- Related: [Product repository architecture](../product/repository-architecture.md) · [Templates](templates/README.md)
