# 01 — Variables

> Written notes. Runnable version: [`notebooks/01_Variables.ipynb`](../notebooks/01_Variables.ipynb).

## What a variable is

**A name bound to an object.** Not a box holding a value — a label pointing at one. Almost every
surprising behaviour in this topic follows from that distinction.

```python
course = "Python"     # creates the name AND binds it
```

There is no declaration keyword. Assignment creates the variable. `=` reads right-to-left:
evaluate the right side, then bind the result to the name on the left.

## Naming rules (enforced — break them and the file will not run)

1. Starts with a letter or `_`.
2. Never starts with a digit.
3. Contains only letters, digits, `_`.
4. Case sensitive — `age`, `Age`, `AGE` are three variables.
5. Cannot be a keyword (`import keyword; keyword.kwlist` lists all 35).

| Valid | Invalid | Why |
|---|---|---|
| `my_var`, `_var`, `myVar`, `MYVAR`, `var2` | `2var` | starts with a digit |
| | `my-var` | reads as subtraction |
| | `my var` | space |
| | `class`, `for` | keyword |

`my.var = 1` is *not* a syntax error — Python reads it as setting an attribute on an object called
`my`, and fails later with `NameError`.

## Conventions (not enforced, but universally expected)

| Style | Example | Used for |
|---|---|---|
| `snake_case` | `total_price` | variables, functions |
| `UPPER_SNAKE` | `MAX_RETRIES` | constants |
| `_leading` | `_internal` | "private" |
| `PascalCase` | `StudentRecord` | classes — avoid for variables |

A good name says what the value *means*: `student_count`, not `n` or `int_students`.

## Multiple assignment

```python
name, age, city = "Yugal", 20, "Kathmandu"   # many names, many values
x = y = z = 0                                # one value, many names
maths, science, english = [88, 92, 79]       # unpacking a sequence
p, q = q, p                                  # swap, no temporary needed
first, *rest = [1, 2, 3, 4]                  # starred name absorbs the remainder
```

Counts must match exactly, or `ValueError` — which is a feature, since a mismatch is nearly always
a bug.

## Dynamic typing

The variable has no type; the **value** does.

```python
x = 4           # int
x = "four"      # str — perfectly legal
print(type(x))
```

## Assignment rebinds; it does not copy

```python
a = [1, 2, 3]
b = a           # a second NAME for the same list
b.append(4)
print(a)        # [1, 2, 3, 4]  — a changed too
print(a is b)   # True

c = a.copy()    # a genuinely separate list
```

With immutable values (`int`, `str`, `tuple`) this is invisible, because nothing can be mutated in
place. With lists and dicts it is a frequent source of confusion.

Assignment is also a **snapshot**, not a live link:

```python
a = 10; b = a; a = 99
print(b)        # 10
```

## Inspecting a variable

```python
type(x)               # exact class
isinstance(x, int)    # class or subclass — the safer check
id(x)                 # identity (memory address)
del x                 # removes the NAME, not necessarily the value
```

Note `isinstance(True, int)` is `True` — `bool` is a subclass of `int`.

## Rules

1. Assignment creates the variable; there is no declaration.
2. `=` evaluates right side first.
3. Names: letter or `_` first, then letters/digits/`_`.
4. Case sensitive.
5. Keywords are off limits.
6. Variables are untyped; values are typed.
7. `b = a` is a second name, not a copy.
8. Unpacking counts must match unless `*starred`.
9. `UPPER_SNAKE` is a promise, not enforcement.
10. `del` removes the label.

## Common mistakes

| Mistake | Result | Fix |
|---|---|---|
| Using before assigning | `NameError` | Assign first; check spelling |
| `Age` vs `age` typo | Silent new variable | One consistent style |
| `2days = 5` | `SyntaxError` | `days_2` |
| `my-var = 5` | `SyntaxError` | `my_var` |
| `class = "X"` | `SyntaxError` | `class_name` |
| `x == 5` meaning to assign | Nothing assigned | `=` assigns, `==` compares |
| `list = [...]` | Built-in shadowed; later crash | `items`, or `list_` |
| `b = a` then mutating `b` | `a` changes | `a.copy()` |

**Built-ins worth protecting:** `list`, `str`, `dict`, `set`, `sum`, `max`, `min`, `type`, `id`,
`input`, `print`, `len`.

**Reference:** [W3Schools — Variables](https://www.w3schools.com/python/python_variables.asp) ·
[Variable Names](https://www.w3schools.com/python/python_variables_names.asp)
