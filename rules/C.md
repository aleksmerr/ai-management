### C

- stay consistent with the convention and style of the surrounding code
- Include order: the file's own header, project headers, 3rd-party headers (ESP-IDF, LVGL, cJSON), standard library
  headers, system headers (POSIX, e.g. `<sys/stat.h>`); include only what the file uses
- Always use braces, even for one-line `if`/`for`/`while` bodies
- New project: use K&R style (function braces on their own line, control statement braces on the same line, 4-space
  indent); existing codebase: match its style

Defaults from the CMU C Coding Standard, for when the surrounding code has no convention:

- Names: functions are verbs (`check_for_errors()`), predicates start with `is_`, units in names (`timeout_ms`),
  `_max`/`_cnt` suffixes for limits and counts
- Lower case with `_` for variables; upper case for macros, enum labels and constants
- `*` next to the variable name; one variable per declaration line
- Initialize every variable
- Space between a keyword and `(`, none between a function name and `(`; no parens around `return` values
- One statement per line; avoid embedded assignments (`d = (a = b + c) + r`), except idioms like
  `while ((c = getchar()) != EOF)`
- Explicit comparisons for non-boolean results: `strcmp(a, b) == 0`, `(n % 4) == 0`; never `if (strcmp(a, b))`
- `switch`: always a `default`, comment intentional fall-through, wrap case-local variables in a block
- Enums: put the error or uninitialized label first; use fixed-width integers for enum values in stored or transmitted
  data (enum size isn't guaranteed)
- `?:` only for simple expressions; `goto` only to jump to cleanup at the end of a function
- No magic numbers: name them with `#define`, `enum` or `const`
- Macros: parenthesize the whole expression and every argument, avoid side effects, multi-statement macros in
  `do { ... } while (0)`, prefix names with the module; prefer `static inline` functions
- Prefer `#if X` over `#ifdef X`; disable code with a named condition (`#if TEMP_DISABLED`) and a comment why, not
  `#if 0`
- Header guards in every header; no data definitions in headers (define in `.c`, `extern` in `.h`)
- Const correctness: `const` for pointer parameters and data the function doesn't change
- Short functions with one purpose
- Check every system call and every `malloc`/`realloc`; include the system error text (`strerror(errno)`) in logs
- Comments document decisions (why this choice), not what the code obviously does; doc comments with
  `@param`/`@return` go with the declaration in the header
