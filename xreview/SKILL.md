---
name: xreview
description: Review the current changes. Use when the user runs /xreview or asks to review the current changes.
---

# xreview
Review the current changes and report real problems. Do not edit code.

1. Set the scope: what the user named, else uncommitted changes (including untracked files) plus the branch diff against the default branch. Stop if there is nothing to review.
2. Read `CLAUDE.md`, `docs/CODE.md` and the plan, if they exist. Read the code around each change, not just the diff.
3. Check for:
   - Bugs, unhandled edge cases and errors
   - Security: missing authorisation, injection, exposed secrets
   - Broken callers, contracts or project rules
   - Missing tests (see `docs/TESTS.md`)
   - Out-of-scope changes, dead code and needless complexity
4. Confirm each finding in the code. Drop guesses and style nitpicks.
5. Report findings, most severe first: severity (high, medium, low), `file:line`, the problem, when it fails, and the fix.
6. End with a one-line verdict: ready to commit or not. If there are no findings, say so. State anything not reviewed.
7. Do not fix or commit unless asked.
