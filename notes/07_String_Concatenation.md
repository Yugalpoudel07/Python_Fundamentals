# 07 — String Concatenation and Formatting

> Written notes. Runnable version: [`notebooks/07_String_Concatenation.ipynb`](../notebooks/07_String_Concatenation.ipynb).

## Concatenation

Joining strings end to end. `+` adds nothing of its own — no space is inserted.

```python
first + last            # "YugalPoudel"
first + " " + last      # "Yugal Poudel"
message += "!"          # build up step by step
"ab" * 3                # "ababab" — repetition
("one " "string")       # adjacent literals join with no operator
```

## Why mixing types fails

`+` is overloaded: it adds numbers and joins strings. Given one of each, Python cannot know which
was meant (`"5" + 5` could be `"55"` or `10`), so it raises `TypeError` rather than guessing. That
refusal is Python being **strongly typed**.

```python
"I am " + 20            # TypeError
"I am " + str(20)       # fixed
f"I am {20}"            # better
```

The dangerous case is when both operands are numeric-looking **strings**: `"5" + "5"` gives `"55"`
with no error at all, and the bug surfaces much later.

## Five ways to build text

```python
"Student " + name + " scored " + str(marks)      # + : exact, verbose, strict
print("Student", name, "scored", marks)          # commas: any type, always spaced, print-only
"Student %s scored %d" % (name, marks)           # % : oldest, still common in logging
"Student {} scored {}".format(name, marks)       # .format()
f"Student {name} scored {marks}"                 # f-string — preferred (3.6+)
```

The difference shows once formatting is involved:

```python
"Percentage: " + str(round(pct, 2)) + "%"        # + needs wrapping
f"Percentage: {pct:.2f}%"                        # f-string states value and format together
f"Percentage: {marks / total * 100:.2f}%"        # and can hold a whole expression
```

## f-string specifiers

| Spec | Meaning | Example |
|---|---|---|
| `.2f` | 2 decimals | `1234.57` |
| `,` | thousands separator | `1,234.57` |
| `>10` `<10` `^10` | right / left / centre in width 10 | |
| `08.2f` | zero-padded | `01234.57` |
| `+.2f` | always show the sign | |
| `.1%` | percentage | `88.3%` |
| `.3e` | scientific | |
| `b` `x` `o` `03d` | binary / hex / octal / padded int | |
| `!r` | use `repr()` | |
| `=` | print expression and value | `count=7` |

Order: `{value:[align][width][,][.precision][type]}`.

## `join()` beats `+=` in loops

```python
out = ""
for w in words:
    out += w + " "        # leaves a trailing space you must strip; O(n²) growth
print(" ".join(words))    # separator goes BETWEEN items by definition
```

Two reasons, and the correctness one matters more than the speed one.

## Plain-text layout

```python
"=" * 40
"MENU".center(40)
f"{item:<12}{price:>10,.2f}"
```

## Rules

1. `+` joins strings and never inserts a space.
2. Both operands must be strings — convert with `str()`.
3. `*` repeats a string a whole number of times.
4. `print` commas handle any type and always insert `sep`.
5. f-strings need the `f` prefix and can hold any expression.
6. `f"{x=}"` prints the expression and its value.
7. `join()` is called on the separator; items must be strings.
8. Prefer `join()` over `+=` in loops.
9. `.format()` placeholders must match the argument count.
10. Adjacent string literals concatenate automatically.

## Common mistakes

| Mistake | Result | Fix |
|---|---|---|
| `"Age: " + 20` | `TypeError` | `str(20)` / f-string |
| `"a" + "b"` expecting a space | `"ab"` | Add `" "` |
| `"5" + "5"` expecting `10` | `"55"` | `int()` first |
| Missing `f` prefix | Braces print literally | Add `f` |
| `"{} {}".format("a")` | `IndexError` | Match the count |
| `", ".join([1,2])` | `TypeError` | `str()` each |
| `+=` in a big loop | Slow, trailing separator | `join()` |

**Reference:** [W3Schools — Concatenate](https://www.w3schools.com/python/python_strings_concatenate.asp) ·
[String Formatting](https://www.w3schools.com/python/python_string_formatting.asp)
