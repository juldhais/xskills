---
name: xplan
description: Draft a plan for a feature or bugfix. Use when the user runs /xplan or asks to plan a feature or fix.
---

# xplan
Challenge the request, interview the user, then draft a short plan. Do not write code.

1. Read the relevant code and docs. Never ask what the repo can answer.
2. Challenge the request. Do not agree by default:
   - Ask why: the problem, who has it, and the cost of not doing it.
   - Propose alternatives with trade-offs: simpler, reuse, or not doing it.
   - Recommend a better approach if there is one. If not, say so.
   - The user decides. Record concerns under risks.
3. Interview with AskUserQuestion, 1-4 questions per call, recommended option first:
   - **Feature:** users, scope, behaviour, edge cases, errors, permissions, data, UI, dependencies, acceptance criteria.
   - **Bugfix:** expected vs actual, steps to reproduce, frequency, environment, start date, impact, suspected cause, fix constraints.
4. Keep asking until nothing is ambiguous. Never assume. Push back on vague or contradictory answers.
5. Summarise and confirm with AskUserQuestion.
6. Draft the plan in short bullets, no prose:
   - **Goal** and non-goals
   - **Decisions:** reasons and rejected alternatives
   - **Design:** current → new. Skip what does not change:
     - Database: tables, columns, indexes, migration
     - Entity: fields, relationships
     - Logic: rules, flow, validation
     - Request/response: endpoints, fields, breaking changes
     - UI: pages, components, states
   - **Steps:** in order, with files to change
   - **Validation:** commands and acceptance checks
   - **Risks** and open items
   - **Model and effort:** suggestion with a one-line reason
7. Ask where to save it (suggest `docs/plans/<name>.md`, or chat only). After approval, save it and add it to **Active plans** in `docs/STATUS.md` (if it exists).
8. Do not implement unless asked.
