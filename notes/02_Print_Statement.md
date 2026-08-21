# 02 — The print() Function

> Written notes. Runnable version: [`notebooks/02_Print_Statement.ipynb`](../notebooks/02_Print_Statement.ipynb).

## What it is

In Python 3, `print` is a **function**, not a statement. Parentheses are compulsory.

```python
print(*objects, sep=' ', end='\n', file=sys.stdout, flush=False)
```

What it does, precisely: call `str()` on every object, join the results with `sep`, write that plus
`end` to `file`. Two consequences —

- any object can be printed (it never raises a "wrong type" error the way `+` does),
- the spacing between values is `sep`, not something you typed.

## The four parameters

| Parameter | Default | Effect |
|---|---|---|
| `sep` | `' '` | goes **between** items only |
| `end` | `'\n'` | goes **after** everything |
| `file` | `sys.stdout` | which stream to write to |
| `flush` | `False` | force immediate output |

```python
print("2026", "08", "21", sep="-")     # 2026-08-21
print("a", "b", "c", sep="")           # abc
print("x", "y", sep="\n")              # x then y on separate lines
print("Loading", end="")               # no newline — next print continues the line
print(*["a", "b"], sep=", ")           # unpack a list into arguments
```

`end="\n"` being the default is the *only* reason each `print()` starts a new line.

## Inserting values into text — five ways

```python
name, marks = "Yugal", 265
print("Student", name, "scored", marks)                  # commas: any type, always spaced
print("Student " + name + " scored " + str(marks))       # +: strings only, exact control
print("Student %s scored %d" % (name, marks))            # % : old style, still in logging
print("Student {} scored {}".format(name, marks))        # .format()
print(f"Student {name} scored {marks}")                  # f-string — preferred
```

### f-string format specifiers

```python
f"{value:.2f}"      # 2 decimal places
f"{value:,}"        # thousands separator
f"{value:>10}"      # right-align in width 10   (< left, ^ centre)
f"{value:08.2f}"    # zero-padded
f"{value:.1%}"      # as a percentage
f"{value:e}"        # scientific
f"{42:b}" / f"{42:x}" / f"{7:03d}"
f"{count=}"         # prints "count=7" — excellent for debugging
f"{value!r}"        # repr instead of str
```

Spec order: `{value:[align][width][,][.precision][type]}`.

## print() returns None

```python
x = print("hi")     # x is None
```

Printing is a side effect. Showing a value and handing it back to the program are different jobs —
use `return` for the second.

## Rules

1. `print` is a function; parentheses required.
2. Every argument passes through `str()`.
3. `sep` between, `end` after.
4. Commas handle mixed types; `+` requires strings.
5. `print()` returns `None`.
6. `print(*seq)` unpacks a sequence.
7. Text needs quotes — `print(hello)` looks for a variable.
8. f-strings need the `f` prefix.
9. `sep`/`end` are keyword-only.
10. `file=sys.stderr` sends output to the error stream.

## Common mistakes

| Mistake | Result | Fix |
|---|---|---|
| `print "hi"` | `SyntaxError` (Python 2) | `print("hi")` |
| `print(hello)` for text | `NameError` | Quote it |
| `print("Age: " + 20)` | `TypeError` | `str(20)` or a comma |
| `print("Hi {name}")` | Braces print literally | Add `f` |
| `print("a","b",sep)` | Wrong output | `sep="..."` |
| `x = print(...)` | `x` is `None` | `return` instead |
| Unclosed quote/paren | `SyntaxError` | Check pairs |

**Reference:** [W3Schools — print()](https://www.w3schools.com/python/ref_func_print.asp) ·
[String Formatting](https://www.w3schools.com/python/python_string_formatting.asp)
