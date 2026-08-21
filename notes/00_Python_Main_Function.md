# 00 — The Python Main Function

> Written notes. The runnable version with experiments and outputs is in
> [`notebooks/00_Python_Main_Function.ipynb`](../notebooks/00_Python_Main_Function.ipynb).

## What a function is

A named block of code that runs only when called. Functions exist so that a piece of logic can be
named, reused, tested in isolation, and hidden behind a meaningful label.

```python
def greet(name):        # definition — creates the function object, runs nothing
    return f"Hi {name}"

greet("Yugal")          # call — the parentheses are what execute the body
```

`greet` is the function. `greet()` is the *result of running* it. Confusing the two is the most
common beginner error with functions.

## Why Python needs no `main` — and why we write one anyway

Python starts executing at line 1 of the file. There is no compulsory entry point the way there is
in C or Java. `main()` is a **convention**, adopted because it:

- gives a reader one obvious place to start,
- keeps the file's top level to definitions and constants only,
- makes the module safe to `import` (nothing happens on import),
- separates "what this program does" from "how each part works".

## `__name__` and the guard

Python sets a variable `__name__` in every module it runs:

| How the file started | `__name__` |
|---|---|
| `python myfile.py` | `"__main__"` |
| `import myfile` | `"myfile"` |

```python
def main():
    ...

if __name__ == "__main__":
    main()
```

That `if` is an ordinary string comparison. It asks: *am I the file the user started, or a library
someone imported?* Code inside runs only in the first case.

### Standard file layout

```python
"""Module docstring."""
import ...                  # imports

CONSTANT = ...              # constants

def helper(): ...           # helper definitions
def main(): ...             # entry point, defined last among the logic

if __name__ == "__main__":  # the call, at the very bottom
    main()
```

## Rules

1. `def` creates; `()` runs. Two separate events.
2. Python has no required `main`.
3. `__name__` is `"__main__"` only when the file is run directly.
4. The guard is written exactly `if __name__ == "__main__":` — double underscores both sides.
5. The `main()` **call** goes at the bottom; definitions go above it.
6. A function with no `return` returns `None`.
7. Top-level code runs on import — keep the top level to definitions.
8. Names are resolved when a line *runs*, not when the function is defined, so `main()` may call
   helpers defined below it.
9. In a Jupyter notebook `__name__` is `"__main__"`, so guarded code runs there too.
10. `print` shows a value; `return` hands it back. Only `return` makes it usable.

## Common mistakes

| Mistake | Result | Fix |
|---|---|---|
| `main` instead of `main()` | Nothing runs, no error | Add `()` |
| `if __name__ == "main":` | Guard never true | `"__main__"` |
| `if __name__ = "__main__":` | `SyntaxError` | `==` compares |
| Missing colon after `def f()` | `SyntaxError` | Every header ends `:` |
| Body not indented | `IndentationError` | Indent 4 spaces |
| Heavy work at the top level | Runs on every import | Move into `main()` |
| `x = f()` where `f` only prints | `x` is `None` | `return` the value |

## Quick reference

```python
def name(param, default=1, *args, **kwargs):
    """Docstring."""
    return value

f = greet                   # functions are objects; this does not call it
print(greet.__doc__)        # the docstring
print(greet.__name__)       # "greet"
```

**Reference:** [W3Schools — Functions](https://www.w3schools.com/python/python_functions.asp) ·
[Modules](https://www.w3schools.com/python/python_modules.asp)
