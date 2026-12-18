---
name: name-a-commit
description: Suggest a one-line commit title for the currently staged (added) files. Only prints the title in chat; never stages or commits.
disable-model-invocation: true
allowed-tools: Bash(git diff:*), Bash(git status:*), Bash(git log:*)
---

Suggest a commit title for the staged changes.

1. Read what is staged: `git diff --cached --name-status`, then `git diff --cached` for the content.
   If nothing is staged, say so in one line and stop. Do not look at unstaged files.
2. Optionally check `git log --format=%s -10` to match the wording style of earlier commits.
3. Reply with the title wrapped in a ready-to-run commit command, as a single-line code block:

   `git commit -m "type: short description"`

   Rules:
   - `type` is one of `feat`, `fix`, `chore`, `refactor`, `docs`, `test`, `perf`, `build`.
   - No scope. Write `feat: text`, never `feat(file): text`.
   - Lowercase, imperative mood, no trailing period, at most 72 characters.
   - Describe what the change does, not which files changed.
   - If the staged changes mix unrelated things, name the main one.

Do not stage, commit, amend, or run any other git command that changes the repository.
Do not add explanations, bullet lists, a body, or attribution lines. Output the command only.
