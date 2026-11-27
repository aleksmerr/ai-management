# C Coding Rules

Based on the [C Coding Standard](https://users.ece.cmu.edu/~eno/coding/CCodingStandard.html), with some deviations.

In a project with existing code, its conventions take priority over this file (see `CLAUDE.md`). Apply these rules to new projects, and to anything the existing code gives no convention for.

## Names

- Make names fit the system. A name like `Thing` or `DoIt` means the design needs another look.
- Name functions after the action they perform, using verbs: `check_for_errors()`, not `error_check()`; `dump_data_to_file()`, not `data_file()`.
- Use prefixes `is_` (asks a question), `get_` and `set_` (read and write a value).
- Use suffixes `_max` (maximum), `_cnt` (current count) and `_key` (key value): `retry_max`, `retry_cnt`.
- Include units in names: `timeout_msecs`, `weight_lbs`.
- Local variables and functions: lowercase with `_` between words.
- Global variables: `g_` prefix (`g_log`). Avoid globals whenever possible.
- Global constants, `#define`s, macros and enum labels: uppercase with `_` between words.
- Put `*` next to the variable name, not the type: `char *name = NULL;`.

## Structures

- Separate name components with `_`.
- Order members by use, then by size (to limit alignment padding), then alphabetically.
- Declare one member per line. Related bitfields may share a declaration, but avoid bitfields in general.
- A member-name prefix is useful (`sc_` for `struct softc`).
- Declare major structures at the top of the file that uses them, or in a header if several files do.

## Braces and control flow

- **Always use braces** with `if`, `else`, `for`, `while` and `do`, even for a single statement.
- **Never use the one-line form.**

```c
/* Correct */
if (1 == somevalue) {
    somevalue = 2;
}

/* Forbidden */
if (1 == somevalue) somevalue = 2;
```

- Put the opening brace on the same line as the control statement and the closing brace on its own line.
- Comment closing braces where it helps to match them: `} /* if valid */`, `} /* end forever */`.
- Format chains as `if (...) {`, `} else if (...) {`, `} else {`, `}`.
- End an `if` / `else if` chain with a final `else` that catches unhandled cases, even if it only logs a message.
- Put the constant on the left side of a comparison: `if (6 == error_num)`.

### switch

- Comment every intentional fall-through.
- Always include `default`, and report an error if it should be unreachable.
- Wrap a case in a block if it declares variables.

### goto, continue, break, ?:

- Use `goto` sparingly, mainly to leave deeply nested loops, and comment why. Put the label alone on its line, outdented from the code that follows. First consider moving the inner code into a function that returns success or failure.
- Use `continue` and `break` sparingly. `continue` can bypass the loop test or the counter update.
- Never mix `continue` and `break` in the same loop.
- With `?:`, parenthesize the condition, keep both branches simple, and split them over separate lines unless they clearly fit on one:

```c
(condition)
    ? long_statement()
    : another_long_statement();
```

## Formatting

- Lines must not exceed 120 characters.
- Put a space between a keyword and its parenthesis (`if (x)`), and none between a function name and its parenthesis (`strcpy(s, s1);`).
- Do not parenthesize return values unnecessarily: `return 1;`.
- Write one statement per line, unless the statements are closely related.
- Declare one variable per line, initialized and documented.
- Keep a block small enough to fit on one screen.

## Variables, expressions and tests

- **Always initialize variables.** Every time.
- Use `const` for parameters and objects that do not change.
- No magic numbers. Name them, preferring `const` or `enum` over `#define` because debuggers show them.
- Compare explicitly instead of relying on non-zero being true: `if (FAIL != f())`, not `if (f())`. The exception is a predicate that returns only true or false and reads that way (`is_valid()`, not `check_valid()`).
- Never test the result of `strcmp` implicitly:

```c
#define STREQ(a, b) (strcmp((a), (b)) == 0)
```

- Avoid assignments inside conditions and other expressions. The accepted idiom is `while (EOF != (c = getchar()))`.
- Document every empty loop body:

```c
while (*dest++ = *src++) {
    ; /* copy until the terminator */
}
```

- Do not use floating point where discrete values are needed. Compare floating-point values with `<=` or `>=`, never `==` or `!=`.
- Use `register` sparingly, only for the few most critical variables.

## Functions

- Keep functions short (about one page), each with a single purpose.

## Error handling

- Check the error return of every system call, unless you deliberately ignore it. Cast to `(void)` for calls such as `printf`.
- Include the system error text in every system error message.
- Check every `malloc` and `realloc`, or use a wrapper that does.

## Enums

- Labels are uppercase, with no trailing comma after the last one.
- Include a label for the uninitialized or error state, first if possible:

```c
enum state { STATE_ERR, STATE_OPEN, STATE_RUNNING, STATE_DYING };
```

- Enum size is not guaranteed. In messages and other transported data, use a fixed-size integer type with named constants.
- Avoid casting between integers and enums.

## Macros and the preprocessor

- Prefer inline functions to macros. A macro that stands for an inline function uses the function's name in uppercase.
- Wrap macro expressions and their arguments in parentheses: `#define ADD(x, y) ((x) + (y))`.
- Wrap multi-statement macros in `do { ... } while (0)` and right-align the backslashes.
- Avoid side effects in macros, and do not pass arguments that have them (`MAX(f(x), z++)`).
- Make macro names unique, for example with a package prefix.
- Never use macros to change the syntax of the language.
- Use TABs consistently within a file when aligning definitions.
- Use `#if`, not `#ifdef`. To test whether a symbol exists, use `#if defined(NAME)`. Include guards are the exception.
- Disable large blocks of code with `#if` and a descriptive macro (`NOT_YET_IMPLEMENTED`, `OBSOLETE`, `TEMP_DISABLED`), not with `/* */`. Comment why the code is disabled.

## Files and headers

- Use `.h` for headers and `.c` for source files.
- Guard every header. The guard name must not start or end with `_`:

```c
#ifndef sys_socket_h
#define sys_socket_h
/* ... */
#endif
```

- Do not define data in headers. Define it once in a `.c` file and declare it `extern` in the header.
- Document why each include is there.
- Include headers in the following order:
    1. The interface header of this implementation (the `.h` file that corresponds to this `.c` file).
    2. Other headers from the same project, as needed.
    3. Headers from other non-standard, non-system libraries.
    4. Headers from "almost-standard" libraries.
    5. Standard C headers (for example `stdint.h`, `string.h`) and system headers (for example `dirent.h`).
- In headers shared with C++, put `extern "C"` declarations inside `#if defined(__cplusplus)`.

## Comments and documentation

- Comments should tell the story of the system and be extractable with Doxygen.
- Document decisions: what was chosen and why.
- Make gotchas explicit with `@param`, `@return`, `@author`, `@version`, `@deprecated`, `@see`, `@todo` and `@bug`.
- Start a keyword comment with the keyword, give it a self-contained summary as its first line, and include the writer's name and the date.
- Put a function's header comment with its declaration in the `.h` file. Functions without a prototype there, such as `main()`, are documented in the `.c` file.

## Design

- Divide the system into layers that talk only to adjacent layers through defined interfaces. If you skip a layer for performance, document it.
- Work around compiler bugs only when forced to use the affected compiler.
- Do not rely on automatic beautifiers to make code readable.
