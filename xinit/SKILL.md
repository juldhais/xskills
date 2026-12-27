---
name: xinit
description: Create or refresh a project's agent docs from templates. Use when the user runs /xinit or asks to set up or standardise project docs for AI agents.
---

# xinit
Create or update these docs from `templates/` (next to this file):

- `CLAUDE.md`: entry point, max ~40 lines, links every other doc
- `docs/CODE.md`: code standard and validation commands
- `docs/TESTS.md`: testing standard
- `docs/DESIGN.md`: UI standard (skip if no UI)
- `docs/STATUS.md`: progress
- `docs/ISSUES.md`: issue tracker

1. Inspect the repo: structure, existing docs, build/test/lint commands.
2. Ask with AskUserQuestion, recommended option first:
   - **Empty repo (no code or project files):** ask what the project is and keep asking until everything is clear: goal, users, main features, stack, structure, UI, data, auth, testing, deployment. Never assume. Summarise and confirm before writing.
   - **Existing repo:** ask only what the repo cannot tell, in one batch.
3. Fill the templates with facts from the repo and the answers. Delete sections that do not apply. Mark unknowns `TODO(user)`.
4. Keep existing rules and issues, moved to the right file. Report any rule you drop. Never delete user files.
5. Write short rules, not prose. Link instead of repeating.
6. Check that links resolve and run the listed commands. In an empty repo, mark commands as planned instead of running them.
7. Report files changed, `TODO(user)` items and unverified commands. Do not commit unless asked.
