# <Web Application Topic Title>

**Status:** Draft
**Last updated:** YYYY-MM-DD
**Applies to:** `typescript-web`

Summary of the frontend pattern (state management, rendering constraint, accessibility rule, or API contract).

## Design constraints

- **Browser boundary:** Specify SSR/static-export constraints (e.g., no runtime Node APIs in static bundles).
- **Accessibility & UX:** Keyboard focus, semantic landmarks, responsive breakpoints, RTL/LTR behavior.
- **Performance:** Bundle impact, rendering cost, Core Web Vitals considerations.

## Implementation pattern

```tsx
// Generic component or hook example without product branding.
```

## Testing requirements

- Unit/component tests covering state transitions and error states.
- End-to-end Playwright verification for user-facing flows.

## Cross-references

- Web index: [web/README.md](../web/README.md)
- Security: [security.md](../web/security.md) · [Shared web security](../../../shared/security/README.md)
