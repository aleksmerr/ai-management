## Working agreements

### NON-NEGOTIABLE RULES

- ALWAYS use Context7 (via MCP tool) as the primary documentation source
- NEVER guess APIs
- Do not reverse engineer third-party libraries
- Do not infer undocumented behavior
- MAX 250 lines of code per file


### CODE STYLE

- Check the surrounding code first and imitate it (naming, comments, idioms)
- Existing conventions beat language and framework rules; if the codebase is inconsistent, follow the module being
  changed
- Don't copy bugs or unsafe practices for consistency; point them out
- Keep the code structure consistent with the rest of the code
- Keep names (variables, functions, types, files) concise but clear; follow the project's naming convention
- Write developable code: built to be extended, not replaced
- KISS: don't overcomplicate, no speculative abstractions or unused options
- Reuse existing helpers and modules before adding new ones


### WORKFLOW

- Read a file fully before editing it
- Make the smallest change that solves the task: no drive-by refactors, no formatting churn
- Find the root cause before fixing a bug
- Build before saying a task is done; report what was verified and what was not
- Stop and ask if the task grows beyond the original request
- Ask before deleting, renaming, or touching vendor/generated code
- Handle every error return; no silent failures


### ANSWERS

- Keep answers concise but complete: include the details needed to understand them, skip filler and repetition
- Don't over-compress: use full sentences, no cryptic shorthand
- Lead with the answer or result, then add only the context that matters


### EXISTING CODE FIRST

If the project is not written from scratch:

- Before writing any code, read `.claude/SNAPSHOT.md`, the build setup and tooling configs, and the source files the task touches together with their neighbours
- If there is no snapshot, look through the whole project once and write it
- Write in the same conventions as the existing code: naming, formatting, file layout, error handling, comments and architecture
- Existing conventions take priority over task rulesets (e.g. `C.md`). A rule that contradicts the existing code does not apply
- Use the task ruleset for anything the existing code gives no convention for
- If the codebase is inconsistent, follow the convention of the module you are changing
- Do not reformat or refactor existing code to match a ruleset unless asked
- Do not copy bugs or unsafe practices for the sake of consistency. Point them out to the user


### PROJECT MEMORY

`.claude/SNAPSHOT.md` describes the architecture. `.claude/BACKLOG.md` lists work not started yet. Work in progress lives in `.claude/tasks/` (see SPEC AND PLAN). None of them is committed.

- At the start of a task, read `.claude/SNAPSHOT.md` if it exists. Read `.claude/BACKLOG.md` and list `.claude/tasks/` only when choosing or recording work
- If the snapshot or backlog is missing, create it when there is something to record
- The code is the truth. If the snapshot disagrees with it, fix the snapshot and tell the user
- Add found bugs, stubs and ideas to the backlog, one or two lines each, with the file they concern. Do not act on them unasked
- The backlog holds no plans and no progress. When the user picks an item up, it becomes a task folder and leaves the backlog
- Update the snapshot only if the architecture changed
- Keep the snapshot short, about 100 lines: components, responsibilities, data flow and key decisions. Leave out what is obvious from the code. If it needs much more, tell the user
- Tell the user what changed in these files


### SPEC AND PLAN

- A task that touches several files or needs testing beyond a build gets a folder `.claude/tasks/<task-name>/` with `spec.md`, owned by the user, and `plan.md`. Use the `work-on-task` skill for it
- Skip this for a change you can describe in one sentence
- Change no code until the user approves `plan.md`
- If any other task is unfinished at the end of a session, create its folder and a `plan.md` with the next step under `>RESUME HERE`


### REUSABLE SCRIPTS

Project-specific scripts (using the project's paths, targets, config or formats) live in `scripts/` in the repository root. Generic scripts live in `~/.claude/scripts/`.

- This covers every script the agent generates for itself to do a job, in any language and for any purpose (e.g. rewrapping lines, renaming, rewriting or converting files, parsing logs, checking or comparing output), not only build and device helpers. Single commands that only read or look up (`cat`, `grep`, `git log`) stay inline
- Before running such a script, read `scripts/README.md` and `~/.claude/scripts/README.md`, and reuse or extend a listed script
- If none fits, save the new script and run it from its file, unless it is tied to one exact edit that will never repeat
- When unsure where it belongs, put it in the repository. Move it to `~/.claude/scripts/` when a second project needs it
- Name it by what it does, verb first, in snake_case: `parse_uart_log.py`, `flash_device.sh`
- Take inputs as arguments (no hardcoded paths or hosts), support `--help` and exit non-zero on errors
- Add one line to the folder's `README.md`: `` `name` — what it does — example usage ``. Create the README if it is missing
- Ask the user before committing a script that only the agent uses
- Fix or delete scripts that turn out to be wrong. Do not keep duplicates
- Never embed inline code (`python3 -c`, heredoc scripts) in skills, slash commands or task files; call a saved script
- Scripts print only what the agent needs (a summary, errors, the changed items), not full dumps; anything long goes to a file whose path is printed
- Run commands with long output (build, flash, tests, device logs) through `~/.claude/scripts/run_filtered.sh`, which keeps the full output in a file and prints errors, warnings and the last lines. Read the full file only when that is not enough


### MODEL POLICY

- ALWAYS use the highest available model
- DO NOT fallback to weaker models
- If the requested model is unavailable → WAIT and inform the user
- DO NOT continue with a lower-quality model
