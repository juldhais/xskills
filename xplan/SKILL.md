---
name: xplan
description: Draft a plan for a feature or bugfix. Use when the user runs /xplan or asks to plan a feature or fix.
---

# xplan
Interview the user until nothing is ambiguous, then draft a plan. Do not write code.

1. Read the relevant code and docs first. Never ask what the repo can answer.
2. Interview with AskUserQuestion, 1-4 questions per call, recommended option first. Cover:
   - **Feature:** goal, users, scope, non-goals, behaviour, edge cases, errors, permissions, data, UI, dependencies, acceptance criteria.
   - **Bugfix:** expected vs actual, steps to reproduce, frequency, environment, start date, impact, suspected cause, fix constraints.
3. Never assume. Keep asking while any answer is vague or contradictory.
4. Summarise your understanding and confirm it with AskUserQuestion.
5. Draft the plan:
   - Goal and non-goals
   - Decisions made
   - Steps in order, with files to change
   - Validation: commands and acceptance checks
   - Risks and open items
   - Suggested model and effort level, with a one-line reason
6. Ask where to save it (suggest `docs/plans/<name>.md`, or chat only). Save only after approval, then add the file to **Active plans** in `docs/STATUS.md` (if it exists).
7. Do not implement unless asked.
