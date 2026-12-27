---
name: xplan
description: Draft a plan for a feature or bugfix. Use when the user runs /xplan or asks to plan a feature or fix.
---

# xplan
Challenge the request, interview the user until nothing is ambiguous, then draft a plan. Do not write code.

1. Read the relevant code and docs first. Never ask what the repo can answer.
2. Challenge the request before planning it. Do not agree by default:
   - Ask why: what problem it solves, for whom, and what happens if it is not done.
   - Propose alternatives with trade-offs, including a simpler version, reusing what exists, or not doing it.
   - If there is a better approach, recommend it and say why. If the request is already the best option, say so.
   - Let the user decide, then plan their choice. Record any concern under risks.
3. Interview with AskUserQuestion, 1-4 questions per call, recommended option first. Cover:
   - **Feature:** goal, users, scope, non-goals, behaviour, edge cases, errors, permissions, data, UI, dependencies, acceptance criteria.
   - **Bugfix:** expected vs actual, steps to reproduce, frequency, environment, start date, impact, suspected cause, fix constraints.
4. Question extensively, over as many rounds as needed. Never assume. Push back on vague, contradictory or weak answers.
5. Summarise your understanding and confirm it with AskUserQuestion.
6. Draft the plan:
   - Goal and non-goals
   - Decisions made, with reasons and rejected alternatives
   - Steps in order, with files to change
   - Validation: commands and acceptance checks
   - Risks and open items
   - Suggested model and effort level, with a one-line reason
7. Ask where to save it (suggest `docs/plans/<name>.md`, or chat only). Save only after approval, then add the file to **Active plans** in `docs/STATUS.md` (if it exists).
8. Do not implement unless asked.
