<!--
Use for: Planning test coverage and acceptance gates for a feature, sprint, or release.
Destination: docs/qa/<name>-test-plan.md (or job artifact)
Delete all HTML hint comments before committing.
-->

# Test plan: <Scope / Feature / Release>

**Status:** Draft
**Last updated:** YYYY-MM-DD

## Scope & policy

- **Target repository / modules:** `<module>`
- **Test policy:** `automated pyramid` | `static gates + live acceptance`
- **Spec references:** `<PRD / FEAT / SCN links>`

## Test levels

| Level | Target | Owner | Gate command |
|---|---|---|---|
| Unit / domain | `<pure logic, mappers>` | Engineer | `<command>` |
| Integration / slice | `<API, DB, events>` | Engineer | `<command>` |
| E2E / UI | `<browser or emulator flows>` | Engineer / Tester | `<command>` |
| Live acceptance | `<fresh environment>` | Tester / Human | `<runbook>` |

## Exit criteria

- [ ] All required automated gates pass with zero skipped security assertions
- [ ] Every acceptance criterion has recorded command output or live observation
