---
name: name-a-commit
description: Suggest a commit name in the form "type: description" (e.g. "feat: add feature") based on the current changes, without committing anything. Use when the user runs /name-a-commit or asks for a commit name, commit title, or commit message suggestion.
argument-hint: "[optional description of the change]"
---

# Name a commit

Suggest one name for a commit and print it. The user commits themselves, so never run `git commit`, `git add`, or any other command that changes the repository or the index.

## Find the changes

If the user described the change in the arguments (`$ARGUMENTS`), name that. Otherwise inspect the repository with read-only commands:

1. `git status --short`
2. `git diff --cached` if anything is staged. Name only the staged changes, because those are what the next commit will contain.
3. If nothing is staged, use `git diff` and read the untracked files listed by `git status`.

If there are no changes and no description, say `No changes to name.` and stop.

## Format

```
<type>: <description>
```

- Never add a scope or any other word in brackets: write `feat: add login form`, not `feat(auth): add login form`.
- Write the description in the imperative mood ("add", not "added" or "adds").
- Start it with a lowercase letter and leave off the final period.
- Keep the whole line short, ideally within 72 characters.

## Types

| Type | Use for |
|------|---------|
| `feat` | Adding, adjusting, or removing a feature of the API or UI |
| `fix` | Fixing an API or UI bug of a preceding `feat` commit |
| `refactor` | Rewriting or restructuring code without altering API or UI behavior |
| `perf` | A special kind of refactor that specifically improves performance |
| `style` | Code style only (white-space, formatting, missing semicolons), with no effect on behavior |
| `test` | Adding missing tests or correcting existing ones |
| `docs` | Changes that exclusively affect documentation |
| `build` | Build tools, dependencies, project version, and other build-related components |
| `ops` | Infrastructure (IaC), deployment scripts, CI/CD pipelines, backups, monitoring, recovery procedures |
| `chore` | Tasks such as the initial commit or modifying `.gitignore` |

If the changes span several types, pick the one that reflects their main purpose. For example, a new feature that comes with its tests and docs is `feat`.

## Output

Reply with only the commit name in a code block, with no explanation, alternatives, or commit body:

```
feat: add feature
```
