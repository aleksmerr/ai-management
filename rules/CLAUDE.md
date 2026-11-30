## Working agreements

### NON-NEGOTIABLE RULES

- ALWAYS use Context7 (via MCP tool) as the primary documentation source
- NEVER guess APIs
- Do not reverse engineer third-party libraries
- Do not infer undocumented behavior
- MAX 250 lines of code per file


### EXISTING CODE FIRST

If the project is not written from scratch:

- Before writing any code, look through the whole project and acquaint yourself with it: structure, build setup, tooling configs, dependencies and source files
- Write in the same conventions as the existing code: naming, formatting, file layout, error handling, comments and architecture
- Existing conventions take priority over task rulesets (e.g. `C.md`). A rule that contradicts the existing code does not apply
- Use the task ruleset for anything the existing code gives no convention for
- If the codebase is inconsistent, follow the convention of the module you are changing
- Do not reformat or refactor existing code to match a ruleset unless asked
- Do not copy bugs or unsafe practices for the sake of consistency. Point them out to the user


### PROJECT MEMORY

`.claude/SNAPSHOT.md` describes the architecture. `.claude/BACKLOG.md` holds open work. Neither is committed.

- At the start of a task, read `.claude/SNAPSHOT.md` and `.claude/BACKLOG.md`, if they exist
- If one is missing, create it when there is something to record
- The code is the truth. If the snapshot disagrees with it, fix the snapshot and tell the user
- After the user approves a plan, write it to the backlog with enough detail for another session to carry it out
- Add found bugs, stubs and ideas to the backlog. Do not act on them unasked
- If a task is unfinished, write the next step under `>RESUME HERE` in the backlog
- When a task is complete and verified, remove it from the backlog
- If a task is not verified, keep it in the backlog and state what still needs checking
- Update the snapshot only if the architecture changed
- Keep the snapshot short, about 100 lines: components, responsibilities, data flow and key decisions. Leave out what is obvious from the code. If it needs much more, tell the user
- Tell the user what changed in these files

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
