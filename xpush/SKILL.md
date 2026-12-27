---
name: xpush
description: Commit and push the current changes. Use when the user runs /xpush or asks to commit and push.
---

# xpush
Commit and push the current changes.

1. Run `git status` and `git diff`. Stop if there is nothing to commit.
2. Stage the changes. Skip secrets (`.env*`, keys, credentials) and build output, and warn the user.
3. Commit with one imperative sentence under ~72 characters, no body.
4. Run `git push`, or `git push -u origin <branch>` if there is no upstream.
5. Never force push, skip hooks or amend. If a step fails, report it and stop.
6. Report the commit message, branch and push result.
