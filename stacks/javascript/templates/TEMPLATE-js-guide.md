# <JavaScript / TypeScript Topic Title>

**Status:** Draft
**Last updated:** YYYY-MM-DD
**Applies to:** `javascript`, `typescript-web`, Node.js services

One concise paragraph explaining the architectural problem or runtime invariant this guide settles. Do not include product-specific domain entities, hostnames, or secrets.

## Core rules

- Rule 1 (e.g., strict compiler option, module boundary, or async error boundary)
- Rule 2
- Rule 3

## Recommended pattern

```ts
// Minimal, runnable example showing the preferred pattern without external repo assumptions.
export async function exampleHandler(signal: AbortSignal): Promise<void> {
  if (signal.aborted) {
    throw new Error("Operation cancelled");
  }
}
```

## Anti-patterns to reject in review

- Avoid `any`, implicit `unknown` swallowing, or un-awaited floating promises.
- Avoid mixing runtime configuration literals with business logic.

## Verification

```bash
pnpm typecheck && pnpm lint && pnpm test
```

## Cross-references

- Shared: [Engineering principles](../../../shared/principles/README.md)
- Stack: [language.md](../language.md)
