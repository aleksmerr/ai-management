# Skills

Reusable instructions that an AI agent loads for a particular task. Each skill is a folder with a `SKILL.md` file.

## Skills

| Skill | Use it for | Command |
|-------|------------|---------|
| [`name-a-commit`](name-a-commit/SKILL.md) | Suggesting a commit command in the form `type: description` for the staged changes, without committing anything | `/name-a-commit` |
| [`work-on-task`](work-on-task/SKILL.md) | Working on a task through a `spec.md` and a reviewed `plan.md` in `.claude/tasks/<task-name>/`, one stage per run | `/work-on-task [task-name]` |

## Usage with Claude Code

1. Copy the skill folder to one of these locations:

| Location | Available in |
|----------|--------------|
| `~/.claude/skills/` | All your projects |
| `.claude/skills/` in a project | That project |

2. Run the skill with its command, or ask for the task and let Claude pick the skill by its description.

## Adding or changing skills

- Name the folder after the skill, in lowercase with `-` between words.
- Start `SKILL.md` with frontmatter containing `name` and `description`. Add `argument-hint` if the skill takes arguments.
- Say in the description what the skill does and when to use it, because Claude chooses skills by it.
- Keep one task per skill.
- State what the skill must not do, such as changing the repository.
- Add new skills to the table above.
