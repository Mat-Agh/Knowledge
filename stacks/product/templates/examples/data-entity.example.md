> **Example only.** Illustrates [TEMPLATE-data-entity](../TEMPLATE-data-entity.md). The real entity files are in `product/data/schema/README.md`, for example `product/data/schema/teams.md`.

# Team

| Status | Owner | Updated | Model concept |
|---|---|---|---|
| Draft | Product | 2026-11-20 | Team (`product/foundation/GLOSSARY.md#team`) |

A team or a group inside one organization. A record without a parent is a
team; a record with a parent is a group of that team.

## Attributes

| Attribute | Type | Required | Meaning | Rules |
|---|---|---|---|---|
| id | identifier | yes | Stable identity | Never reused |
| parent_id | identifier | no | The team this group belongs to | Must reference a record whose own parent_id is empty |
| name | text | yes | Display name | Unique among siblings |
| status | enum | yes | `active`, `archived` | |

## Relations

| Relation | To | Cardinality | Meaning |
|---|---|---|---|
| parent | Team | many-to-one, optional | Group → team |
| memberships | Membership | one-to-many | Members and their role in this team or group |

## Lifecycle

See `product/model/LIFECYCLES.md`.

## Privacy and retention

Contains no personal data. Archived records are kept for audit.
