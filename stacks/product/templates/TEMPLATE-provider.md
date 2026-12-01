<!--
Template: Provider
Use for: one provider (an external system or the product itself): its MCP tools and the skills the product curates from them.
Copy to: product/catalog/providers/PRV-short-name.md
Example: ../product/catalog/providers/PRV-github.md
Commercial availability (which package sells it) is a Business fact; link to it.
How the lists are kept current: ../product/catalog/SKILL_REGISTRY.md
-->
# PRV-<name> — <Provider name>

| Status | Delivery | Category | Owner | Updated | Last checked against the vendor |
|---|---|---|---|---|---|
| Draft | Not started | <tool category> | Product | YYYY-MM-DD | YYYY-MM-DD |

<!-- Summary: what the provider is, what organizations use it for, which products it covers. -->

## Connection

| Question | Answer |
|---|---|
| MCP server | <!-- vendor endpoint, or "adapter MCP server shipped by the product" --> |
| Server kind | <!-- vendor_mcp / adapter_mcp / built_in --> |
| What a tool needs | <!-- site URL, cloud id, organization… (providers.tool_fields) --> |
| Shared access (per team or organization) | <!-- API token, GitHub App, service account…; who sets it up --> |
| Personal access (per member), and the reason shown | <!-- personal sign-in; the sentence members see --> |
| Scopes | <!-- OAuth scopes or permission groups --> |
| Packages that include it | <!-- link to business/offering/PACKAGES.md --> |

## Skills offered

One row per skill. Exposure `offered` seeds a default template activity.

| Skill key | Name people see | MCP tool (fixed arguments) | Main inputs | Targets | Execution | Acts as | Always confirm | Auto retry | Time limit |
|---|---|---|---|---|---|---|---|---|---|

## MCP tools

Every tool the server lists, and what the product does with it.

| MCP tool | Group | Kind | Used as |
|---|---|---|---|

<!-- Kind: read / write / destructive. Used as: a skill key, "harness only", or "off". -->

## Default template workflows using it

<!-- Links into ../DEFAULT_WORKFLOWS.md -->

## Limits and failure behavior

<!-- Rate limits, previews, costs, outages, expired access: what the record shows. Link scenarios. -->

## Sources

<!-- Vendor pages checked, with the date. -->

## Related
