---
name: work-on-task
description: Work on a task through an issue and a reviewed plan kept in .claude/tasks/<task-name>/ (issue.md, plan.md). Use when the user runs /work-on-task, points at a task folder, issue.md or plan.md, asks to plan, start, continue or resume a task, or gives a task that touches several files or needs testing beyond a build.
argument-hint: "[task-name]"
---

# Work on a task

Each task has a folder `.claude/tasks/<task-name>/` with `issue.md`, written by the user, and `plan.md`, written by you and approved by the user. The files are not committed. They let any session continue the task without the conversation that started it.

Skip all of this for a change you can describe in one sentence. Just make it.

## Find the task

The task name is `$ARGUMENTS`. If it is empty, list `.claude/tasks/`. If there is one task, use it. If there are several, ask which. If the user described new work instead of naming a task, pick a short lowercase name with `-` between words.

Then do the one stage below that matches the state of the folder, and stop where it says to stop.

## Stage 1: no `issue.md`

Create `issue.md` from this template. Fill in what the user has already told you and leave the rest for them. Then stop and ask them to complete it.

```markdown
# <title>

## Goal or problem

## Acceptance criteria

## Environment

## Steps to reproduce

## Logs

## Constraints
```

Project rules may require more, for example the chip and board revision in `Embedded.md`. Add those headings.

## Stage 2: `issue.md` but no `plan.md`

1. If the acceptance criteria or anything the project rules require is missing, ask for it and stop.
2. Read `.claude/SNAPSHOT.md` if it exists, then only the code the issue concerns.
3. Write `plan.md`. Change no code.
4. Show the plan and ask the user to approve or correct it. Stop.

`plan.md` contains:

- `Status: DRAFT` on the first line
- For bugs, the root cause hypothesis and the evidence for it
- Steps as checkboxes, each naming the files it touches and how it is verified
- Risks, and whatever else the project rules require of a plan
- Open questions. Ask them; do not guess the answers

Keep it short enough to review in a few minutes. If it grows past about 80 lines, split the task and tell the user.

## Stage 3: `plan.md` with `Status: DRAFT`

Apply the user's corrections and show the plan again. When they approve it, set `Status: APPROVED`. Then suggest running `/clear` and this skill again, so the implementation starts with a clean context. Go on in the same session only if the user says so.

## Stage 4: `plan.md` with `Status: APPROVED`

1. Read `issue.md` and `plan.md`. Start at `>RESUME HERE` if it is there, otherwise at the first unticked step.
2. Carry out one step. Verify it the way the plan says.
3. If the user must verify it, for example on hardware, stop and say exactly what to check.
4. Tick the step when it is done and verified. If it is done but not verified, leave it unticked and note what still needs checking.
5. Go on to the next step.

If reality differs from the plan, stop, update `plan.md`, set `Status: DRAFT` and get approval again. Do not drift from the plan silently.

If you stop before the task is finished, write the next step under `>RESUME HERE` in `plan.md`.

## Finish

When the acceptance criteria are met and verified, tell the user what was only built, what was tested and what was not checked. Delete the task folder only when they agree.

Tell the user what you changed in the task files.
