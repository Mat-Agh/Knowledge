<!--
Use for: Enumerating positive, negative, edge, concurrency, and security test vectors.
Destination: docs/qa/<feature>-scenarios.md or tests/
Delete all HTML hint comments before committing.
-->

# Scenario matrix: <Feature>

**Status:** Draft
**Last updated:** YYYY-MM-DD

| ID | Category | Given | When | Expected result | Verification target | Status |
|---|---|---|---|---|---|---|
| `TC-01` | Happy path | | | | `<test file / manual>` | Pending |
| `TC-02` | Authz / tenant | | | `403` / `404` | | Pending |
| `TC-03` | Validation | | | `400` `validation_failed` | | Pending |
| `TC-04` | Concurrency / retry | | | Idempotent or `409` | | Pending |
| `TC-05` | Offline / dependency down | | | Fail closed / retry UI | | Pending |
