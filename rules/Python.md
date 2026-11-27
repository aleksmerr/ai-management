# Python Coding Rules

Based on [PEP 8](https://peps.python.org/pep-0008/).

In a project with existing code, its conventions take priority over this file (see `CLAUDE.md`). Consistency within a module matters most, then within the project. Never break backwards compatibility just to comply with these rules. Ignore a rule where it makes code less readable.

## Layout

- Indent with 4 spaces. Never mix tabs and spaces. Use tabs only in code that already uses them.
- Limit lines to 79 characters, and comments and docstrings to 72. A team may raise the code limit to 99 for code it maintains.
- Wrap long lines inside parentheses, brackets or braces rather than with backslashes.
- In continuation lines, either align with the opening delimiter or use a hanging indent with no arguments on the first line.
- Align a closing bracket with either the first character of the last item's line or the first character of the line that opens the construct.
- Break lines before binary operators, unless the existing code breaks after them.
- Surround top-level functions and classes with two blank lines, and methods with one. Use blank lines sparingly inside functions.
- Encode files as UTF-8, without an encoding declaration.

## Imports

- Put imports at the top of the file, after the module docstring and comments, before globals and constants.
- Import one module per line. `from subprocess import Popen, PIPE` is fine.
- Group imports in this order, separated by blank lines:
    1. Standard library.
    2. Third-party libraries.
    3. Local application or library.
- Prefer absolute imports. Explicit relative imports are acceptable.
- Avoid wildcard imports (`from module import *`), except to republish an internal interface as a public API.
- Put module dunders (`__all__`, `__version__`) after the docstring and before imports. `from __future__` imports come before them.

## Strings and whitespace

- Pick single or double quotes and stay consistent. Use the other kind to avoid escaping.
- Use double quotes for triple-quoted strings.
- No trailing whitespace.
- No whitespace just inside brackets, before `,`, `;` or `:`, or before the bracket of a call or index: `spam(ham[1], {eggs: 2})`.
- In slices, treat `:` as a binary operator with equal spacing on both sides, and omit it next to an omitted value: `ham[lower+offset : upper+offset]`, `ham[1:9]`.
- Put one space around assignments, comparisons and Boolean operators. Never add spaces to align operators.
- With mixed priorities, consider spacing only the lowest-priority operators: `hypot2 = x*x + y*y`.
- No spaces around `=` for keyword arguments and unannotated defaults: `def f(real, imag=0.0)`. Use them when annotated: `def f(sep: str = None)`.

## Statements and trailing commas

- Write one statement per line: no `if x: do_something()`.
- A one-element tuple needs a trailing comma: `FILES = ('setup.cfg',)`.
- In multi-line collections and argument lists, put one item per line with a trailing comma, and the closing delimiter on its own line.

## Comments and docstrings

- Keep comments up to date. A wrong comment is worse than none.
- Write comments in English, as complete sentences.
- Start each block comment line with `# `, indented like the code it describes.
- Use inline comments sparingly, at least two spaces after the code, and never to state the obvious.
- Write docstrings ([PEP 257](https://peps.python.org/pep-0257/)) for all public modules, functions, classes and methods. Describe non-public methods in a comment after the `def` line.
- Close a one-line docstring on the same line, and a multi-line one on its own line.

## Naming

| Item | Convention |
|------|------------|
| Modules, packages | `lowercase`, short. Underscores are allowed in modules, discouraged in packages |
| Classes | `CapWords` |
| Exceptions | `CapWords`, with the `Error` suffix for errors |
| Type variables | Short `CapWords`, with `_co` or `_contra` for variance |
| Functions, methods, variables | `lower_case_with_underscores` |
| Constants | `UPPER_CASE_WITH_UNDERSCORES` |
| Non-public members | `_leading_underscore` |

- Write acronyms in capitals: `HTTPServerError`.
- Never use `l`, `O` or `I` as single-character names.
- Name the first argument `self` in instance methods and `cls` in class methods.
- Avoid clashes with keywords using a trailing underscore: `class_`.
- Use `__double_underscore` only to avoid name conflicts in classes meant to be subclassed.
- Never invent `__dunder__` names.

## Interfaces and inheritance

- Decide whether each attribute is public. If in doubt, make it non-public.
- Declare the public API in `__all__`, and still prefix internal names with `_`.
- Expose simple data attributes directly. Use properties only for cheap behaviour without side effects.
- Do not rely on names another module merely imports.

## Programming recommendations

- Compare with `None` using `is` or `is not`. Write `is not None`, not `not ... is None`.
- Do not use `if x:` when you mean `if x is not None:`.
- Do not compare Booleans with `True` or `False`: `if greeting:`.
- Test empty sequences by truth value: `if not seq:`.
- Use `isinstance()` instead of comparing types.
- Use `startswith()` and `endswith()` instead of slicing.
- Use `def`, not a lambda bound to a name.
- Build strings in performance-sensitive code with `''.join()`.
- If implementing ordering, implement all rich comparisons, for example with `functools.total_ordering()`.
- Be consistent with returns: if any `return` has a value, write `return None` explicitly elsewhere, including at the end.

## Exceptions and resources

- Derive exceptions from `Exception`, and design hierarchies around what callers need to catch.
- Catch specific exceptions. Avoid bare `except:`, unless you log the traceback or clean up and re-raise.
- Keep `try` blocks minimal, and put the success path in `else`.
- Chain replacements with `raise X from Y`. With `from None`, carry the relevant details into the new exception.
- Prefer `OSError` subclasses to checking `errno`.
- Manage resources with `with`, or `try`/`finally`.
- Expose context managers that do more than acquire and release a resource through named methods.
- Do not use `return`, `break` or `continue` to jump out of a `finally` block.

## Annotations

- Use [PEP 484](https://peps.python.org/pep-0484/) syntax.
- Space annotations as `code: int`, `label: str = "x"` and `def f() -> int:`.
- If annotations serve another purpose, put `# type: ignore` near the top of the file.
