## Working agreements

### NON-NEGOTIABLE RULES

- ALWAYS use Context7 (via MCP tool) as the primary documentation source
- NEVER guess APIs
- Do not reverse engineer third-party libraries
- Do not infer undocumented behavior
- MAX 250 lines of code per file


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

`.claude/SNAPSHOT.md` describes the architecture. `.claude/BACKLOG.md` lists work not started yet. Work in progress lives in `.claude/tasks/` (see ISSUE AND PLAN). None of them is committed.

- At the start of a task, read `.claude/SNAPSHOT.md` if it exists. Read `.claude/BACKLOG.md` and list `.claude/tasks/` only when choosing or recording work
- If the snapshot or backlog is missing, create it when there is something to record
- The code is the truth. If the snapshot disagrees with it, fix the snapshot and tell the user
- Add found bugs, stubs and ideas to the backlog, one or two lines each, with the file they concern. Do not act on them unasked
- The backlog holds no plans and no progress. When the user picks an item up, it becomes a task folder and leaves the backlog
- Update the snapshot only if the architecture changed
- Keep the snapshot short, about 100 lines: components, responsibilities, data flow and key decisions. Leave out what is obvious from the code. If it needs much more, tell the user
- Tell the user what changed in these files


### ISSUE AND PLAN

- A task that touches several files or needs testing beyond a build gets a folder `.claude/tasks/<task-name>/` with `issue.md`, written by the user, and `plan.md`. Use the `work-on-task` skill for it
- Skip this for a change you can describe in one sentence
- Change no code until the user approves `plan.md`
- If any other task is unfinished at the end of a session, create its folder and a `plan.md` with the next step under `>RESUME HERE`


### REUSABLE SCRIPTS

Project-specific scripts (using the project's paths, targets, config or formats) live in `scripts/` in the repository root. Generic scripts live in `~/.claude/scripts/`.

- Before writing a helper script, read `scripts/README.md` and `~/.claude/scripts/README.md`, and reuse or extend a listed script
- Save a script only if it is likely to be needed again (build or flash helpers, log parsers, data conversion, device queries). One-off commands stay inline
- When unsure where it belongs, put it in the repository. Move it to `~/.claude/scripts/` when a second project needs it
- Name it by what it does, verb first, in snake_case: `parse_uart_log.py`, `flash_device.sh`
- Take inputs as arguments (no hardcoded paths or hosts), support `--help` and exit non-zero on errors
- Add one line to the folder's `README.md`: `` `name` — what it does — example usage ``. Create the README if it is missing
- Ask the user before committing a script that only the agent uses
- Fix or delete scripts that turn out to be wrong. Do not keep duplicates

### MODEL POLICY

- ALWAYS use the highest available model
- DO NOT fallback to weaker models
- If the requested model is unavailable → WAIT and inform the user
- DO NOT continue with a lower-quality model


<!-- context7 -->
Use Context7 MCP to fetch current documentation whenever the user asks about a library, framework, SDK, API, CLI tool, or cloud service -- even well-known ones like React, Next.js, Prisma, Express, Tailwind, Django, or Spring Boot. This includes API syntax, configuration, version migration, library-specific debugging, setup instructions, and CLI tool usage. Use even when you think you know the answer -- your training data may not reflect recent changes. Prefer this over web search for library docs.

Do not use for: refactoring, writing scripts from scratch, debugging business logic, code review, or general programming concepts.

## Steps

1. Always start with `resolve-library-id` using the library name and the user's question, unless the user provides an exact library ID in `/org/project` format
2. Pick the best match (ID format: `/org/project`) by: exact name match, description relevance, code snippet count, source reputation (High/Medium preferred), and benchmark score (higher is better). If results don't look right, try alternate names or queries (e.g., "next.js" not "nextjs", or rephrase the question). Use version-specific IDs when the user mentions a version
3. `query-docs` with the selected library ID and the user's full question (not single words)
4. Answer using the fetched docs
<!-- context7 -->
