# Skills

Personal Claude Code skills. Each skill is a folder with a `SKILL.md`; run it with `/<name>`.

| Skill | Purpose |
|---|---|
| `xinit` | Create or refresh project agent docs (`CLAUDE.md`, `docs/CODE.md`, `docs/TESTS.md`, `docs/DESIGN.md`, `docs/STATUS.md`) from templates |
| `xplan` | Challenge the request, interview the user, then draft a plan for a feature or bugfix |
| `xstart` | Implement a plan from `xplan`, recording progress in the plan and `docs/STATUS.md` |
| `xtest` | Write and run tests following `docs/TESTS.md` |
| `xreview` | Review the current changes and report problems by severity |
| `xverify` | Verify `xreview` findings by testing each one, then ask which to fix |
| `xpull` | Pull the latest changes and resolve merge conflicts |
| `xpush` | Commit with a one-sentence message and push |

## Install
From the Claude Code plugin marketplace:
```
/plugin marketplace add juldhais/xskills
/plugin install xskills@xskills
```

Or clone manually:
```bash
git clone https://github.com/juldhais/xskills.git ~/.claude/skills
```

## Typical flow
1. `/xinit`: set up the project docs.
2. `/xplan`: challenge, clarify and plan the work.
3. `/xstart`: implement the plan.
4. `/xtest`: write and run tests.
5. `/xreview`: review the changes.
6. `/xverify`: prove the review findings with tests, then choose which to fix.
7. `/xpush`: commit and push. Use `/xpull` to sync first.

## Layout
```
<skill>/
  SKILL.md       frontmatter (name, description) + short steps
  templates/     optional supporting files
```

## Adding a skill
Add `<name>/SKILL.md`, then list it in `.claude-plugin/plugin.json` and the table above. Keep the description to one short sentence plus the trigger.
