# Code standard

## Scope
Change only {{folders}}. Ignore {{others}} unless asked.

## Structure
```
{{one line per top-level folder: role and stack}}
```

## Rules
- Source of truth: {{layer or file that others must follow}}
- Authorisation: {{model}}
- Naming: {{per language; identifiers vs UI text}}
- Comments: only for a non-obvious why
- Secrets: never commit them. Local config lives in {{location}}

## Validation
- Build: `{{command}}`
- Lint: `{{command}}`
- Tests: see `docs/TESTS.md`
