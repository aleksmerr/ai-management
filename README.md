# ai-management

Skills, rules, output styles, prompt templates and general ideas on how to use AI agents more effectively.

## Contents

| Folder | Contents | Details |
|--------|----------|---------|
| [`rules/`](rules/) | Rulesets that tell agents how to work on a project: general agreements, C, Python, embedded and ESP-IDF | [README](rules/README.md) |
| [`skills/`](skills/) | Reusable instructions for particular tasks | [README](skills/README.md) |
| [`output-styles/`](output-styles/) | Styles that change the agent's role and how it responds | [README](output-styles/README.md) |
| [`workflow.md`](workflow.md) | Suggested workflow for a task: spec, plan, build, verify, review | Read it |
| [`prompt-template.md`](prompt-template.md) | How to write a prompt for a coding agent | Read it |

## Which one to use

| You want to | Use |
|-------------|-----|
| Set standards that apply to all work in a project | A rule |
| Give instructions for a task you do from time to time | A skill |
| Change how the agent behaves with you during a session | An output style |

## Usage

Clone the repository and copy what you need into your project or your `~/.claude/` folder. Each folder's README explains where the files go. The instructions are written for Claude Code.