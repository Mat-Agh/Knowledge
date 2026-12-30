# HTTP API conventions

**Status:** Active
**Last updated:** 2026-12-30

Wire rules for every HTTP API, whatever the server stack. Contracts are
design-first (OpenAPI 3.1) and change in the same change as the code; broker and
WebSocket payloads publish AsyncAPI and versioned JSON Schemas
([events](events.md)). Errors: [errors.md](errors.md).

## Surfaces and versions

Version by path prefix and keep surfaces separate:

| Prefix (example) | Audience | Authentication |
|---|---|---|
| `/api/v1` | Public REST clients | Member access token (proof-of-possession where supported) |
| `/ws/v1` | Public WebSocket | Short-lived single-use ticket obtained over REST |
| `/setup/v1` | One-time installation setup | A one-use setup credential exchanged for an HttpOnly session |
| `/admin/v1` | Browser administration (BFF) | Opaque HttpOnly session cookie plus CSRF token |
| `/internal/v1` | Service to service only | mTLS service identity; never exposed by the edge |

A breaking change is a new version. The edge aggregates only public routes.

Choose the prefix by who calls the route and how they authenticate, never by which
service answers it. One service may serve several prefixes. When two audiences need
the same resource, each prefix has its own route and contract.

## Wire rules

| Concern | Rule |
|---|---|
| Field names | camelCase |
| Enum values | lowercase snake_case through one shared wire-enum contract |
| IDs | Opaque UUID strings |
| Time | UTC ISO-8601 strings, produced by the presentation mapper from typed domain values |
| Lists | Opaque cursor pagination with a bounded page size; never database offsets on the wire |
| Retryable creates and confirmations | Mandatory `Idempotency-Key`; the same key returns the same result |
| Concurrency | Optimistic: `ETag`/`If-Match` or a version field, answered with 409/412 on conflict |
| Correlation | `X-Correlation-Id`, generated when absent or invalid, echoed in errors and logs |
| Identity | Tenant and actor come from the authenticated principal, never from the body |
| Empty responses | `204 No Content` |

## Resource naming

Public and administration paths follow `/{audience}/v1/{collection}/{id}/{sub-collection}`,
where `{audience}` is a prefix from the table above.

- The public API is resource-oriented: nouns in paths, CRUD as `GET`, `POST`,
  `PATCH`, `DELETE`.
- Service, module and deployment names never appear in a public or administration
  path. Such a name ties clients to the current split, so splitting or merging
  services would break them.
- Collections are plural nouns; path segments are lowercase kebab-case
  (`/team-invitations/{id}`). No trailing slash and no empty segment.
- Name a resource after its domain meaning, not after a screen, a table or a
  generic word such as `items` or `data`.
- Prefer `collection/{id}/collection` and never nest more than three collections.
  Nest only what cannot exist without its parent. A resource with its own unique
  ID gets a top-level path: `/orders/{id}`, not `/customers/{id}/orders/{id}`.
- A category is a query filter, not a path segment, when an item can belong to
  several categories or move between them:
  `/providers?category=<category>`, not `/<category>/providers`. Otherwise
  reclassifying an item changes its URL.
- Moving or renaming a path is a breaking change. Keep the old path working until
  its clients have moved.
- A non-CRUD operation is a `POST` to an action sub-resource
  (`POST /surfaces/{id}/leave`, `POST /invitations/accept`). That is the intended
  pattern, not a violation; do not contort it into nouns.
- The internal mesh may be RPC-shaped (`/internal/v1/decisions/...`), because it
  carries decisions and commands, not resources.

## No secrets in URLs

Never put an access token, refresh token, invitation token, one-time code, password
or personal data in a path or query string. URLs end up in access logs, browser
history and `Referer` headers. Send credentials in a header or cookie, and other
secrets in a request body: `POST /invitations/inspect` with the token in the body,
not `GET /invitations/{token}`.

Two narrow exceptions exist because the receiver accepts nothing else. Both are
short-lived, limited to one purpose and redacted from logs:

- the single-use [WebSocket ticket](../../stacks/kotlin/backend/spring/realtime-and-websocket.md);
- a [presigned object-storage URL](../../stacks/kotlin/backend/spring/file-storage-and-media.md).

## Authentication patterns

- Access tokens: short-lived signed JWTs with issuer, audience, subject, session,
  tenant and role claims; bound to a device key (DPoP `cnf.jkt`) where clients
  support it.
- Refresh tokens: opaque, stored only as hashes, device-bound, rotated on every
  use; replay revokes the session family.
- Browser sessions: an opaque handle in a `__Host-` cookie with `Secure`,
  `HttpOnly`, `SameSite=Strict`, plus a server-issued CSRF token on mutations.
- Realtime: a single-use ticket fetched over authenticated REST, consumed by the
  WebSocket handler.

## Contract files

| Surface | File | Owner |
|---|---|---|
| Public REST | `docs/api/openapi/<service>.yaml` | The owning service |
| Events and frames | `docs/api/asyncapi/<service>.yaml` | The producing service |
| Shared schemas | `docs/api/schemas/*.schema.json` | `core/contracts` owner |

Contract change order: update the contract, then the code, then tell consumers
through the cross-project docs in the same change.

## Where these rules differ from public guidelines

The naming rules agree with the public guidelines listed below. These differences
are deliberate; do not "correct" them.

| Topic | Rule here | Public guideline |
|---|---|---|
| Version | In the path (`/api/v1`): visible in routing, logs and edge rules | Zalando forbids URL versions and uses media-type versions ([115](https://opensource.zalando.com/restful-api-guidelines/#115), [114](https://opensource.zalando.com/restful-api-guidelines/#114)) |
| Base path | An audience prefix, so each audience has its own authentication and edge exposure | Zalando advises against `/api` as a base path ([135](https://opensource.zalando.com/restful-api-guidelines/#135)) |
| Non-CRUD operations | `POST` to an action sub-resource | Zalando keeps URLs verb-free and models the action as a resource ([141](https://opensource.zalando.com/restful-api-guidelines/#141), [138](https://opensource.zalando.com/restful-api-guidelines/#138)) |
| JSON field names | camelCase | Zalando uses snake_case ([118](https://opensource.zalando.com/restful-api-guidelines/#118)) |
| Path segments | kebab-case, as Zalando does ([129](https://opensource.zalando.com/restful-api-guidelines/#129)) | Google uses camelCase collection names ([AIP-122](https://google.aip.dev/122)) |

## Sources

- [Zalando RESTful API guidelines](https://opensource.zalando.com/restful-api-guidelines/): plural names (134), kebab-case (129), nesting (145, 147)
- [Microsoft: web API design](https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design): no paths beyond collection/item/collection, no mirroring of internal structure
- [RFC 9110, section 17.9](https://www.rfc-editor.org/rfc/rfc9110.html#section-17.9): sensitive information in URIs
- [RFC 6750, section 5.3](https://www.rfc-editor.org/rfc/rfc6750.html#section-5.3): no bearer tokens in page URLs

## Navigation

- Up: [API contracts](README.md) · [Shared foundations](../README.md)
