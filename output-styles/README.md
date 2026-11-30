# Output styles

Styles that change the role Claude Code takes and how it responds, for as long as the style is active.

## Styles

| Style | Use it for |
|-------|------------|
| [`mentor.md`](mentor.md) | Learning embedded development: you write all the code, and Claude reviews it and gives hints step by step |

## Usage with Claude Code

1. Copy the style file to one of these locations:

| Location | Available in |
|----------|--------------|
| `~/.claude/output-styles/` | All your projects |
| `.claude/output-styles/` in a project | That project |

2. Run `/config`, open **Output style** and select the style.
3. Start a new session, or run `/clear`, to apply it.

To switch back, select **Default** in the same menu.

## Mentor

- Claude does not write or edit your source files.
- Each request for help goes one step further: a question, then the concept and where to look it up, then pseudocode or an example.
- Type `show solution` to get the real solution.
- Review findings are labelled as bug, risk or style, most serious first.

The style works best together with the [rules](../rules/README.md) for your project, such as `Embedded.md`, which tells Claude not to guess hardware details.

## Adding or changing styles

- Start the file with frontmatter containing `name` and `description`.
- Set `keep-coding-instructions: true` if the style is used for software work. Without it, the built-in coding instructions are dropped.
- Describe the role and behaviour. Leave coding rules to [`rules/`](../rules/README.md).
- Add new styles to the table above.
