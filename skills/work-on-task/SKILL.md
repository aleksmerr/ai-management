---
name: work-on-task
description: Work on a task through a spec and a reviewed plan kept in .claude/tasks/<task-name>/ (spec.md, plan.md). Use when the user runs /work-on-task, points at a task folder, spec.md or plan.md, asks to plan, start, continue or resume a task, or gives a task that touches several files or needs testing beyond a build.
argument-hint: "[task-name]"
---

# Work on a task

Each task has a folder `.claude/tasks/<task-name>/` with `spec.md`, owned by the user, and `plan.md`, written by you and approved by the user. The spec says what and why, the plan says how. The files are not committed. They let any session continue the task without the conversation that started it.

Skip all of this for a change you can describe in one sentence. Just make it.

## Find the task

The task name is `$ARGUMENTS`. If it is empty, list `.claude/tasks/`. If there is one task, use it. If there are several, ask which. If the user described new work instead of naming a task, pick a short lowercase name with `-` between words.

If the folder has an `issue.md` and no `spec.md`, it comes from an older version of this skill. Treat it as the spec and offer to rename it.

Then do the one stage below that matches the state of the folder, and stop where it says to stop.

## Stage 1: no `spec.md`

1. Read `.claude/SNAPSHOT.md` if it exists. If the user's description leaves open what is in scope, how success is checked or which behaviour is wanted, interview them: ask a few focused questions at a time and do not guess the answers.
2. Create `spec.md` from the template below and fill in what you know. The user owns the spec, so mark anything you assumed as a question instead of stating it as fact.
3. Stop and ask the user to review and complete it.

```markdown
# <title>

## Goal or problem

## Acceptance criteria

## Out of scope

## Constraints

## Context
Environment, steps to reproduce, logs, links. Only what applies.

## Open questions
```

Acceptance criteria are checks someone can run or observe: a command and its expected output, a test, a measurable behaviour. "Works correctly" is not one.

Project rules may require more, for example the chip and board revision in `Embedded.md`. Add those headings.

## Stage 2: `spec.md` but no `plan.md`

1. If the acceptance criteria are missing or cannot be checked, if open questions remain, or if the project rules require something that is missing, ask for it and stop.
2. Read `.claude/SNAPSHOT.md` if it exists, then only the code the spec concerns. For a wide search across many files, use an Explore subagent and keep the decisions in the main session.
3. Write `plan.md`. Change no code.
4. Show the plan and ask the user to approve or correct it. Stop.

`plan.md` contains:

- `Status: DRAFT` on the first line
- For bugs, the root cause hypothesis and the evidence for it
- Steps as checkboxes. Each step is small enough to review and verify on its own, names the files it touches and says how it is verified
- A `Verification` section: the evidence that shows each acceptance criterion is met (command output, test results, a screenshot), not just that it builds
- Risks, and whatever else the project rules require of a plan
- Open questions. Ask them; do not guess the answers

Keep it short enough to review in a few minutes. If it grows past about 80 lines, split the task and tell the user.

## Stage 3: `plan.md` with `Status: DRAFT`

Apply the user's corrections and show the plan again. When they approve it, set `Status: APPROVED`. Then suggest running `/clear` and this skill again, so the implementation starts with a clean context. Go on in the same session only if the user says so.

## Stage 4: `plan.md` with `Status: APPROVED`

1. Read `spec.md` and `plan.md`. Start at `>RESUME HERE` if it is there, otherwise at the first unticked step.
2. Carry out one step. Verify it the way the plan says.
3. If the user must verify it, for example on hardware, stop and say exactly what to check.
4. Tick the step when it is done and verified. If it is done but not verified, leave it unticked and note what still needs checking.
5. Go on to the next step.

If reality differs from the plan, stop, update `plan.md`, set `Status: DRAFT` and get approval again. Do not drift from the plan silently. If the spec itself turns out to be wrong or incomplete, tell the user; do not edit it yourself.

If you stop before the task is finished, write the next step under `>RESUME HERE` in `plan.md`.

## Finish

1. Run the checks in the `Verification` section and show the evidence for each acceptance criterion.
2. Review the changes against the spec in a fresh subagent that has not seen the implementation. Ask it to check every acceptance criterion and edge case from `spec.md`, to report only gaps that affect correctness and to skip style. Fix real gaps; do not add code for findings that are not.
3. Tell the user what was only built, what was tested and what was not checked.
4. If the architecture changed, update `.claude/SNAPSHOT.md` and say so.
5. Delete the task folder only when the user agrees.

Tell the user what you changed in the task files.
