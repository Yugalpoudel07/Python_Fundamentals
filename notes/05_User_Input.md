# 05 — User Input

> Written notes. Runnable version: [`notebooks/05_User_Input.ipynb`](../notebooks/05_User_Input.ipynb).

## `input()`

```python
variable = input(prompt)
```

Two facts that explain almost everything about this topic:

1. Execution **pauses** at the call until Enter is pressed.
2. It **always returns a `str`** — even when the user typed `42`, even when they typed nothing.

```python
name = input("Name: ")        # "Yugal"      -> str
age  = input("Age: ")         # "20"         -> str, NOT int
blank = input("Enter: ")      # ""           -> str
```

## The bug this causes

```python
x = input("First: ")    # "10"
y = input("Second: ")   # "20"
x + y                   # "1020"  <- concatenation, silently wrong
x - y                   # TypeError — at least this one is loud
```

`+` is the dangerous case: it produces a valid-looking result rather than an error.

## Convert at the point of input

```python
age    = int(input("Age: "))
height = float(input("Height: "))
```

Reads inside-out: ask, then convert. Keeps the conversion next to the data source so no variable
ever holds a string the rest of the code assumes is a number.

## Handle failure

```python
try:
    n = int(input("Number: "))
except ValueError:
    print("That was not a whole number.")
```

| Input | `int()` result |
|---|---|
| `"twenty"` | `ValueError` — not numeric |
| `"12.5"` | `ValueError` — numeric but not an integer |
| `""` | `ValueError` — nothing to parse |
| `"  30  "` | `30` — `int()` strips whitespace itself |

Catch `TypeError` too if the value might be `None`.

## Clean text input

`int()` forgives whitespace; **string comparison does not**.

```python
answer = input("Continue? ").strip().lower()
if answer == "yes":
    ...
```

`.strip()` for all text input; add `.lower()` whenever comparing against a fixed word.

## A validating loop

```python
def ask_marks(prompt):
    while True:
        raw = input(prompt).strip()
        try:
            value = int(raw)
        except ValueError:
            print("Not a whole number."); continue
        if not 0 <= value <= 100:
            print("Must be 0-100."); continue
        return value
```

Two distinct checks: *unparseable* (the `except`) and *parseable but unreasonable* (the range
check). Conversion is not validation.

## Several values from one line

```python
a, b, c = input("Three numbers: ").split()        # splits on any whitespace
nums = [int(n) for n in input().split()]
name, age, course = input().split(",")            # splits on exactly ","
```

Unpacking enforces the count — a mismatch raises `ValueError`.

## Rules

1. `input()` always returns `str`.
2. Execution pauses until Enter.
3. The prompt is an argument: `input("Name: ")`.
4. Convert at the source: `int(input(...))`.
5. `int("12.5")` raises — use `int(float(x))` if truncation is intended.
6. `int()`/`float()` tolerate whitespace; comparison does not.
7. `.strip()` text; `.lower()` before comparing.
8. `bool(input())` is `True` for any non-empty string, including `"False"`.
9. `.split()` turns one line into many values.
10. Wrap conversions in `try/except ValueError` in any program a real person will use.

## Common mistakes

| Mistake | Result | Fix |
|---|---|---|
| Forgetting to convert | `"10"+"20"` = `"1020"` | `int()` at input |
| `int(input())` on `"abc"` | Crash | `try/except ValueError` |
| `int(input())` on `"12.5"` | `ValueError` | `float()`, or `int(float(x))` |
| `bool(input("y/n"))` | Always `True` | Compare: `== "y"` |
| Not stripping | `"yes " != "yes"` | `.strip()` |
| Ignoring case | `"Yes" != "yes"` | `.lower()` |
| `input "Name: "` | `SyntaxError` | It is a function |
| Variable named `input` | Built-in destroyed | `user_input` |
| Validating type but not range | Accepts marks of 150 | Add a range check |

**Reference:** [W3Schools — User Input](https://www.w3schools.com/python/python_user_input.asp) ·
[Try Except](https://www.w3schools.com/python/python_try_except.asp)
