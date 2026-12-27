---
name: xtest
description: Write and run tests following the project's docs/TESTS.md. Use when the user runs /xtest or asks to test a change, feature or fix.
---

# xtest
Test the change by the rules in `docs/TESTS.md`.

1. Read `docs/TESTS.md`, `CLAUDE.md` and `docs/CODE.md`. If `docs/TESTS.md` is missing, stop and suggest `/xinit`.
2. Set the scope: what the user named, else uncommitted changes plus the branch diff. If empty, ask with AskUserQuestion.
3. List the missing tests at the levels `docs/TESTS.md` requires.
4. Write them in the documented location and style. Reuse existing fixtures and helpers.
5. For a bug fix, show the test fails without the fix and passes with it.
6. Run the affected tests, then whatever `docs/TESTS.md` defines as done. Use only documented commands.
7. On failure, fix the code. Never skip, disable or weaken a test. If the test or a rule looks wrong, ask.
8. Use `/xtestweb` for browser flows unless `docs/TESTS.md` says otherwise.
9. Report tests added, commands run, pass/fail counts, coverage if measured, and anything not run or covered. Do not commit unless asked.
