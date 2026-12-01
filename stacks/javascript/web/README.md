# TypeScript web applications

**Status:** Active
**Last updated:** 2026-12-01

Static-exported Next.js / React TypeScript web clients, design systems, API integration, and browser verification. Applies [../language.md](../language.md) alongside the cross-cutting [shared foundations](../../../shared/README.md).

## Chapters

| Topic | Document | Summary |
|---|---|---|
| Principles | [principles.md](principles.md) | Web engineering standards, simplicity, accessibility, correctness gates |
| Architecture | [architecture.md](architecture.md) | App Router layout, feature slices, state boundaries, routing |
| Library stack | [library-stack.md](library-stack.md) | Next.js, React, Tailwind/CSS tokens, pnpm workspace choices |
| API client | [api-client.md](api-client.md) | Typed fetch clients, auth headers, retries, RFC 9457 error mapping |
| UI design system | [ui-design-system.md](ui-design-system.md) | Tokens, primitives, responsive layout, RTL/LTR and dark mode |
| Security | [security.md](security.md) | CSP, XSS sanitization, token storage, CSRF/origin boundaries |
| Testing | [testing.md](testing.md) | Unit, component, and Playwright E2E verification gates |
| Build & deployment | [build-and-deployment.md](build-and-deployment.md) | Static export, bundle budgets, asset optimization, CI/CD |
| Tools | [tools.md](tools.md) | `pnpm`, TypeScript, ESLint, Prettier, Playwright commands |
| Code samples | [code-samples.md](code-samples.md) | Reference hooks, API client wrappers, form & error components |
| Review checklist | [review-checklist.md](review-checklist.md) | Pre-MR and reviewer verification gate for web changes |

## Navigation

- Up: [JavaScript stack](../README.md) · [Stacks](../../README.md)
- Sibling: [Node.js runtime](../node/README.md) · [Templates](../templates/README.md)
