# Rules

Rulesets that tell AI agents how to work on a project. `CLAUDE.md` applies to every project, and the other files are added depending on the task.

## Files

| File | Use it for | Contents | Sources |
|------|------------|----------|---------|
| [`CLAUDE.md`](CLAUDE.md) | Every project | Working agreements, existing code conventions, project memory, issue and plan workflow, reusable scripts, model policy, documentation lookup | Own rules |
| [`C.md`](C.md) | C code | Naming, control flow, formatting, error handling, macros, headers, comments | [C Coding Standard](https://users.ece.cmu.edu/~eno/coding/CCodingStandard.html), with deviations |
| [`Embedded.md`](Embedded.md) | Any embedded project | Hardware access, memory, interrupts, timing, non-volatile memory, safety, issues and plans | General embedded practice, not checked against a reference |
| [`ESP-IDF.md`](ESP-IDF.md) | ESP-IDF projects | Components, configuration, errors, FreeRTOS, events, NVS, security | [ESP-IDF documentation](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/) and own recommendations |
| [`Python.md`](Python.md) | Python code | Layout, imports, naming, comments, exceptions, annotations | [PEP 8](https://peps.python.org/pep-0008/) |

## Which files to combine

| Project | Files |
|---------|-------|
| C | `CLAUDE.md`, `C.md` |
| Bare-metal or generic RTOS firmware in C | `CLAUDE.md`, `Embedded.md`, `C.md` |
| ESP-IDF firmware | `CLAUDE.md`, `ESP-IDF.md`, `Embedded.md`, `C.md` |
| Python | `CLAUDE.md`, `Python.md` |

## Priority

When rules differ, the one higher on this list applies:

1. Conventions of the existing code
2. Framework rules (`ESP-IDF.md`)
3. Domain rules (`Embedded.md`)
4. Language rules (`C.md`, `Python.md`)

`CLAUDE.md` applies alongside all of them. Consistency with existing code never justifies copying bugs or unsafe practices.

## Usage with Claude Code

1. Copy `CLAUDE.md` to the root of your project.
2. Copy the task files you need, for example into a `rules/` folder in the project.
3. Import them at the end of the project's `CLAUDE.md`:

```markdown
@rules/ESP-IDF.md
@rules/Embedded.md
@rules/C.md
```

`CLAUDE.md` keeps the architecture in `.claude/SNAPSHOT.md`, work not started yet in `.claude/BACKLOG.md`, and work in progress as per-task `issue.md` and `plan.md` files in `.claude/tasks/`. Add all three to the project's `.gitignore`.

`CLAUDE.md` hands planned tasks to the [`work-on-task`](../skills/work-on-task/SKILL.md) skill. Install it as described in the [skills README](../skills/README.md).

`CLAUDE.md` requires the Context7 MCP server for documentation lookup. Set it up, or remove those rules.

## Adding or changing rules

- Put each rule in the most general file where it is true, and do not repeat it in more specific files.
- State exceptions in the more specific file.
- Write short, imperative rules that can be checked.
- Name the source of rules taken from elsewhere, and verify framework APIs against current documentation.
- Add new files to the tables above.
