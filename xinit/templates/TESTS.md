# Testing standard

Framework: {{framework and runner}}. File naming: {{pattern}}. Fixtures: `{{path}}`.

## Levels
| Level | Covers | Location | Command |
|---|---|---|---|
| Unit | {{pure logic, no I/O}} | `{{path}}` | `{{command}}` |
| Integration | {{DB, API, queues}} | `{{path}}` | `{{command}}` |
| E2E | {{critical user flows}} | `{{path}}` | `{{command}}` |

## Rules
- New logic needs unit tests. New endpoints and integrations need integration tests.
- Every bug fix needs a test that fails before the fix.
- Test behaviour through public interfaces, not implementation details.
- Keep tests isolated and deterministic: no shared state, real network, unseeded randomness or real clock.
- Mock only {{external APIs, clock, email}}. Use the real {{database}}.
- Never use production data or real secrets.
- Never skip, disable or weaken a test to pass. Fix the code, or ask.

## Commands
- All: `{{command}}`
- Single test or file: `{{command}}`
- Coverage: `{{command}}`, target {{percentage}}

## Done
Affected tests and {{full suite / CI job}} were run and pass. Report anything not run.
