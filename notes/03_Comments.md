# 03 — Comments

> Written notes. Runnable version: [`notebooks/03_Comments.ipynb`](../notebooks/03_Comments.ipynb).

## What a comment is

A line the interpreter deliberately ignores. Zero runtime cost — comments are stripped before
compilation, and code with and without them produces byte-for-byte identical bytecode.

Python has exactly **one** comment syntax: `#`. Everything from `#` to the end of that physical
line is ignored. There is no `/* ... */`.

```python
# A full-line comment
total = price * 0.9    # an inline comment (PEP 8: two spaces before the #)
# print(debug_value)   # commented-out code
```

For several lines, stack `#` on each. Most editors do this with `Ctrl + /`.

## `#` inside a string is just a character

```python
print("Trending: #python")     # the # here is data
tag = "#100DaysOfCode"         # an ordinary string
```

The tokenizer decides by context: a `#` met while inside a string literal belongs to the string.

## Comment vs. string literal vs. docstring

```python
"""
This looks like a block comment but it is a STRING LITERAL —
Python creates the object and throws it away. Not free, not ignored.
"""

def area(r):
    """Return the area of a circle. r is in metres."""   # <- a DOCSTRING
    return 3.14159 * r ** 2

print(area.__doc__)   # docstrings are stored on the object
help(area)            # and surface in help(), IDE tooltips and generated docs
```

- `#` — a note to whoever **edits** the code. Vanishes at compile time.
- Docstring — documentation for whoever **uses** the code. Stored in `__doc__`.
- A docstring must be the **first** statement in a function/class/module; put anything before it
  and it is just a discarded string.

## Commenting out for debugging

```python
data = [3, 1, 2]
data.sort()
# data.reverse()      # disabled to test whether this was the bug
```

Fastest way to answer "is *this* line the problem?". Discipline: delete commented-out code once the
question is answered — git remembers it.

## Comments cannot form a block body

```python
def empty():
    # TODO: write this later
    pass                # required — a comment is not a statement
```

Comments are exempt from indentation rules (stripped first) but cannot satisfy them.

## Good vs bad comments

```python
# BAD — restates the code, must be updated every edit, adds nothing
count = count + 1   # add 1 to count

# GOOD — carries information that is nowhere in the code
RETRY_LIMIT = 3     # the payment API rejects a 4th attempt within 60s
timeout_ms = 1500   # milliseconds, not seconds — the SDK is inconsistent here
```

**The test:** could a competent reader work this out from the code alone? If yes, do not write it.
If no, do not leave it out.

## Rules

1. `#` runs to the end of the physical line.
2. No block-comment syntax — stack `#`.
3. `#` inside a string is a character.
4. Comments are removed before compilation — zero cost.
5. A bare triple-quoted string is a *statement*, not a comment.
6. The first string in a function/class/module is a docstring.
7. Comments need not match indentation but cannot form a block — use `pass`.
8. PEP 8: two spaces before an inline `#`, then `# ` and a space.
9. Explain **why**; the code already shows **what**.
10. A wrong comment is worse than no comment.

## Common mistakes

| Mistake | Result | Fix |
|---|---|---|
| `// comment` or `/* */` | `SyntaxError` | Use `#` |
| Commenting out the only line of a block | `IndentationError` | Add `pass` |
| Assuming `"""..."""` is ignored | It is evaluated | Use `#` |
| Restating the code | Noise; goes stale | Explain the reason |
| Large blocks of dead commented code | Clutter | Delete it |
| Comment contradicts code after an edit | Misleads the reader | Edit both together |
| Docstring after the first statement | No longer a docstring | Make it first |

**Reference:** [W3Schools — Comments](https://www.w3schools.com/python/python_comments.asp)
