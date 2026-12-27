---
name: xpull
description: Pull the latest changes and resolve merge conflicts. Use when the user runs /xpull or asks to pull or merge.
---

# xpull
Pull from the remote and resolve any conflicts.

1. Run `git status`. If there are uncommitted changes, ask with AskUserQuestion: commit, stash or cancel.
2. Run `git pull`. If there are no conflicts, report and stop.
3. Resolve each conflict by reading both sides and the surrounding code. Keep both intents.
4. If the intent is unclear, never guess. Show both versions and ask: keep ours, keep theirs or combine.
5. Check that no conflict markers remain, then run the build or tests (see `docs/CODE.md`).
6. Stage the resolved files and commit with a one-sentence message.
7. Never force, reset or discard changes. If a step fails, report it and stop. Do not push unless asked.
