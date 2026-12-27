---
name: xstart
description: Implement a plan created by xplan. Use when the user runs /xstart or asks to start implementing the plan.
---

# xstart
Implement the plan step by step and record progress. Never guess: ask with AskUserQuestion.

1. Find the plan in the chat or `docs/plans/`. If there are none or several, ask which to use.
2. Read the plan, `CLAUDE.md` and `docs/CODE.md`. Ask if a step is unclear or conflicts with the code.
3. Implement the steps in order. Touch only files in scope.
4. After each step, run the validation commands and the plan's checks. Fix failures before moving on.
5. Mark the step done in the plan file (if any) and update `docs/STATUS.md`. Compact it: keep only in-progress items and the last 10 completed. Keep the plan's state in **Active plans** current and remove the plan when all its steps are done.
6. If the plan must change, stop and ask. Record the change in the plan file.
7. Report what was done, validated and left. Do not commit unless asked.
