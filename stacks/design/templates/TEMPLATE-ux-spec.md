<!--
Use for: Mapping a product feature or screen onto client/web UX flows, states, accessibility, and acceptance.
Destination: docs/features/UX-<feature>.md or design/screens/<feature>.md
Delete all HTML hint comments before committing.
-->

# UX-<feature> — <Title>

**Status:** Draft
**Last updated:** YYYY-MM-DD
**Owner:** <design or client owner>

## Product references

<!-- Link the owning PRD, feature specification (FEAT-*), design frames, and backend endpoints. Never copy them. -->

- Feature spec: `<link>`
- Design source: `<Figma link or frame reference>`
- Backend contract: `<OpenAPI link>`

## Summary

<!-- What the user can accomplish once this ships, in two or three sentences. -->

## Goals and non-goals

- **Goals:** <what is in scope>
- **Non-goals:** <explicit exclusions>

## Surfaces

| Screen | Route / key | Entry points |
|---|---|---|
| `<ScreenName>` | `<route-or-key>` | <where user enters> |

## User flows

<!-- Numbered steps per flow, naming triggers, backend calls, and navigation transitions. -->

## States

| Screen | Loading | Empty | Error | Offline | Unauthorized |
|---|---|---|---|---|---|
| `<ScreenName>` | | | | | |

## Accessibility and localization

- Screen-reader labels and semantic landmarks
- Keyboard / focus traversal order
- Dynamic text scaling and truncation rules
- RTL mirroring and bidirectional isolation (`<bdi>` / directional formatting)
- Copy keys across supported locales

## Acceptance

<!-- Runtime UI/UX verification checks and required evidence. -->
