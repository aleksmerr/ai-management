# Suggested workflow

How to work with an AI coding agent on a task: write the spec, review the plan, build in a clean session, check the result. The `work-on-task` skill runs this workflow.

## Where it comes from

The loop is spec, plan, implement, verify. Anthropic's [best practices for Claude Code](https://code.claude.com/docs/en/best-practices) describe the same steps: have Claude interview you until it can write a spec, build from the spec in a fresh session, give Claude a check it can run, and review the diff against the spec in a fresh subagent.

There is little hard evidence that spec-driven workflows improve outcomes. Most sources are practitioner guidance. The main critical source is Birgitta Böckeler's [article on martinfowler.com](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html). She found that heavy tools produce too many documents for small tasks and that agents do not always follow written specs. This workflow therefore stays light, and a task folder lives only as long as the task.

## When to use it

| Change | Process |
|--------|---------|
| Describable in one sentence | Make it. No spec, no plan |
| Touches several files, is unclear, or needs testing beyond a build | Full workflow below |
| Exploring, with no fixed goal yet | A plain prompt. Correct as you go |

## Files

Each task has a folder `.claude/tasks/<task-name>/`, not committed.

| File | Owner | Says |
|------|-------|------|
| `spec.md` | You | What and why: goal, acceptance criteria, scope, constraints, open questions |
| `plan.md` | The agent, approved by you | How: root cause (bugs), checkbox steps, verification, risks, open questions |

Other project memory:

| File | Holds |
|------|-------|
| `.claude/SNAPSHOT.md` | The architecture, about 100 lines |
| `.claude/BACKLOG.md` | Work not started yet, one or two lines each |

## Stages

1. **Spec.** Describe the task. If it is unclear, ask the agent to interview you, then review the `spec.md` it writes. Every acceptance criterion must be something that can be run or observed. The agent must not guess answers to open questions.
2. **Plan.** The agent reads the spec and the relevant code and writes `plan.md` without changing code. A wide code search goes to a subagent, so it stays out of the main context. Decisions stay in the main session. Review the plan and correct it.
3. **Approve.** Set `Status: APPROVED`. No code changes before this.
4. **Build.** Run `/clear`, then the skill again, so the build starts with a clean context. The agent does one step at a time, verifies it, and ticks it. If reality differs from the plan, it stops and the plan is approved again.
5. **Verify.** The agent runs the checks from the plan's `Verification` section and shows the evidence: command output, test results or a screenshot. "All tests pass" alone is not evidence.
6. **Review.** A fresh subagent that has not seen the implementation compares the changes with the spec. Ask for gaps that affect correctness and tell it to skip style. A reviewer asked to find problems always finds something, and fixing everything adds code nobody needs.
7. **Close.** The agent reports what was built, tested and not checked. Update the snapshot if the architecture changed. Delete the task folder when you agree.

## Habits that keep it working

- `/clear` between unrelated tasks. After two failed corrections on one point, `/clear` and write a better prompt instead of a third correction.
- Keep `plan.md` reviewable in a few minutes, about 80 lines. If it grows, split the task.
- Finish or delete task folders. A stale spec is worse than none.
- If you stop early, the agent writes the next step under `>RESUME HERE` in `plan.md`.
- Keep standing rules, such as build commands and style, in `CLAUDE.md`, not in specs.
- Subagents cost extra tokens and do not give a smarter answer. Use them for wide searches and for fresh-eyes review.

## Prompts

[`prompt-template.md`](prompt-template.md) shows how to write the prompts that start these stages.

## Sources

- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)
- [Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)
- [How to write a good spec for AI agents](https://addyosmani.com/blog/good-spec/)
- [How to Use a Spec-Driven Approach for Coding with AI](https://blog.jetbrains.com/junie/2025/10/how-to-use-a-spec-driven-approach-for-coding-with-ai/)
