---
name: xskill
description: Create a new skill. Use when the user runs /xskill or asks to make a skill.
---

# xskill
Create a skill in `~/.claude/skills/<name>/SKILL.md`.

1. Ask for the missing details in one AskUserQuestion call: name, purpose, trigger. Suggest options.
2. If the skill exists, read and improve it instead of overwriting.
3. Write the frontmatter, with a one-sentence description plus the trigger:
   ```
   ---
   name: <lowercase-hyphen-name>
   description: <what it does>. Use when <trigger>.
   ---
   ```
4. Write a short body: a one-line purpose, then numbered steps. Rules, not prose.
5. Add `templates/` or other files only if needed.
6. Report the path. Do not commit unless asked.
