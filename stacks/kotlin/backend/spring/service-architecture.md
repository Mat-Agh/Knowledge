# Service architecture

**Status:** Active
**Last updated:** 2026-12-30

the repository is a set of independently deployable Spring Boot services. This chapter
covers topology and ownership. Runtime detail lives in
../architecture/OVERVIEW.md; invariants live in
[00-engineering-principles.md](principles.md).

## Topology

```mermaid
flowchart LR
  App["application/*: one deployable per service"] --> Feature["feature/*: slices owned by one service"]
  App --> Core["core/*: contracts, security, persistence, events, web, observability"]
  Feature --> Core
  Feature -. "forbidden: another service's feature" .-> Other["feature/* of another service"]
  App -- "facts: outbox to broker" --> Broker["Message broker"]
  App -- "decisions: internal mTLS HTTP, fail closed" --> Peer["Another service"]
```

- **Facts** (something happened) travel on the message broker through the
  transactional outbox and inbox ([Outbox and inbox](events-outbox-inbox.md)).
- **Current decisions** (may this actor do this now?) use authenticated internal
  HTTP and fail closed ([Security](security.md)).

## How many services

Start with one durable service that holds every business feature as a separate
module. Split out another deployable only for a reason you can name.

| Situation | Choose |
|---|---|
| One team, one release, a single host or small cluster, or boundaries still moving | One durable service, plus gateways without a database where needed |
| Long-lived connections, or slow and unreliable outgoing calls | A separate gateway that owns no durable database |
| A feature with proven different scaling, availability, security or release needs, and a stable boundary | A second durable service with its own database |

Each extra durable service adds a database, a credential, backups, memory and
cross-service consistency work. On a single host it also shares the same point of
failure, so splitting there does not add host-level resilience.

Keep the single service easy to split later:

- Each feature owns its tables. Another feature uses its domain interface or its
  events, never its tables, entities or `*JpaSource`.
- One database credential cannot enforce that ownership, so a build check must fail
  on cross-feature SQL and imports of another feature's `data/` package.
- A gateway receives facts as events and asks the durable service for current
  decisions. It never connects to the database, and never stores or logs the
  credentials it is handed for a call.
- Public paths do not reveal the split
  ([HTTP conventions](../../../../shared/api/http-conventions.md#resource-naming)).

## Service ownership

Each durable service owns its domain database, its Flyway history and its
credential. Cross-service database reads and foreign keys are forbidden. A
service that keeps only ephemeral state (for example a realtime gateway) owns no
durable domain database.

Keep this table true. It is the first thing a reviewer checks.

| Service | Owns (data and behaviour) | Database |
|---|---|---|
| `<service>` | `<aggregates and use cases>` | `<db name, or none>` |

## Feature-to-service compile rule

A feature under `feature/*` compiles into exactly one owning `application/*`
service. Shared infrastructure belongs in `core/*` only when it is stable and
feature-agnostic. When two services need the same behaviour, one owns it and the
other asks over HTTP or reacts to its facts.

## Naming feature modules

Name a feature after its business capability, with the conventional industry term,
as a singular lowercase noun. Never name it after a screen, a user role, a
technology, the product or an everyday word.

| Use | Covers | Instead of |
|---|---|---|
| `authentication` | Proving identity: sign-in, sessions, devices, recovery | `login`, `auth` |
| `authorization` | Roles, permissions and permission checks | `access`, `rights` |
| `membership` | Members, invitations and team membership | `users`, `people` |
| `organization` | Organization settings, teams and groups | `company`, `directory` |
| `notification` | Channels, subscriptions and sending | `alerts`, `sms` |
| `integration` | External tool connections and their credentials | `tools`, `<provider>` |
| `audit` | The security and change trail | `logs`, `history` |
| `reporting` | Metrics and exports | `dashboard`, `stats` |

- Keep `authentication` and `authorization` apart, and never shorten either to
  `auth`: the short form hides which one is meant.
- `admin` is an audience, not a feature. Administration routes belong to the
  feature whose data they change.
- A provider adapter inside an integration gateway may carry the provider's name.
- A module name is internal. It never appears in a public path.

## Public contract prefixes

| Prefix | Audience | Owner |
|---|---|---|
| `/api/v1` | Public REST clients | `<service>` |
| `/ws/v1` | Public WebSocket | `<service>` |
| `/admin/v1` | Administration BFF | `<service>` |

## Adding a service

1. Write an ADR: why a new deployable, what it owns, what it never owns.
2. Add `application/<service>` with its own Flyway location and credential.
3. Move or create the owned features; update the ownership table above.
4. Add OpenAPI/AsyncAPI documents and the internal routes it exposes.
5. Update deployment, CI image jobs and the architecture overview.

## Sources

- [Martin Fowler: Monolith First](https://martinfowler.com/bliki/MonolithFirst.html): the cost of running many services, and why boundaries are easier to move inside one
- [microservices.io: Database per service](https://microservices.io/patterns/data/database-per-service.html): ownership options, their drawbacks, and why ownership needs an enforced barrier

## Navigation

- Up: [Spring Boot services](README.md) · [Kotlin](../../README.md)
