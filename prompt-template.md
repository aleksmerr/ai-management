# Prompt template

How to write a prompt for a coding agent. It follows Anthropic's [best practices for Claude Code](https://code.claude.com/docs/en/best-practices). The agent can read your code but not your head, so a prompt should give it what it cannot find itself.

## What a good prompt contains

| Part | Say | Example |
|------|-----|---------|
| Symptom or goal | What is wrong or wanted, in terms you can observe | "Login fails after the session times out" |
| Where | The files, functions or module, or a file to imitate | "Look at token refresh in `src/auth/`" |
| Done | A check that gives pass or fail | "Write a failing test that reproduces it, then fix it" |
| Constraints | Choices only you know: scope, libraries, approach | "No new libraries. Follow the pattern in `HotDogWidget.php`" |
| Scope | How much you want, if more than the minimum | "Be ambitious: empty and error states, not only the layout" |
| Evidence | What to show you at the end | "Show the command and its output" |

Leave out what the agent can see in the code. Standing rules, such as build commands and style, belong in `CLAUDE.md`, not in every prompt.

## Template

```text
<Symptom or goal, in terms I can observe.>

Where: <files, functions or a file to follow>.
Done when: <check to run and the result expected>.
Constraints: <approach, libraries, what not to touch>.
Evidence: <what to show me at the end>.
```

Delete lines that do not apply. A short prompt with the right facts beats a long one.

## Examples

| Instead of | Write |
|------------|-------|
| "Fix the login bug" | "Users report login fails after the session times out. Look at token refresh in `src/auth/`, write a failing test that reproduces it, then fix it. Show me the test output." |
| "Add a calendar widget" | "Follow the pattern in `HotDogWidget.php` and build a calendar widget that lets you pick a month and page between years. No new libraries." |
| "Review this" | "Use a subagent to review the diff against `spec.md`. Check every acceptance criterion and the listed edge cases. Report gaps that affect correctness and skip style." |

## Give the agent the material

- A file: reference it with `@path/to/file` so its content is included.
- An image: paste the screenshot of the design or the error.
- Output: pipe it in, for example `cat error.log | claude -p "what is going on here"`.

## When you do not know yet

Do not work it all out before prompting. Ask the agent to interview you:

```text
I want to <goal> but have not thought it through yet. Interview me until you could write the spec, then write it to .claude/tasks/<task-name>/spec.md.
```

The agent asks focused questions about the parts you have not decided, such as scope, behaviour on errors and what is out of scope. Review the spec, then start a fresh session to plan and build from it (see [`workflow.md`](workflow.md)).

## Habits

- Give the agent a check it can run: a test, a build, a linter, a diff against a fixture. Without one, it stops when the work looks done.
- Ask for evidence, such as the command and its output, not "all tests pass".
- If you care which of two reasonable approaches it picks, say so. It cannot read that from the code.
- Phrases like "think step by step" or "be thorough" are ordinary text, not switches. Thinking effort is a separate setting, described in the model configuration docs. "Be ambitious" does help with scope.
- Correct early: watch the first minute and press `Esc` when the agent drifts. After two failed corrections on one point, run `/clear` and write a better prompt.
- When asking for a review, say "skip style". Otherwise the reviewer finds something to fix every time.
