# 06 — Strings

> Written notes. Runnable version: [`notebooks/06_Strings.ipynb`](../notebooks/06_Strings.ipynb).

## Definition

A string is an **immutable sequence of Unicode characters**. Three facts in five words:

- **Sequence** — ordered, has a length, supports indexing, slicing and looping.
- **Unicode** — any script, not just ASCII.
- **Immutable** — cannot be changed; every "modification" returns a new string.

## Creating

```python
'single'      "double"                    # identical
"It's fine"   'She said "hi"'             # pick the delimiter to suit the content
"""multi
line"""                                   # keeps real newlines
str(42)   "ab"*3   "-".join(["a","b"])   f"{2+3}"   chr(65)
"adjacent " "literals join"               # implicit concatenation
```

## Indexing

```
 text  =  P    y    t    h    o    n
 index    0    1    2    3    4    5
 neg     -6   -5   -4   -3   -2   -1
```

```python
text[0]     # 'P'
text[-1]    # 'n'  (last)
len(text)   # 6
text[6]     # IndexError
```

## Slicing `[start:stop:step]`

```python
s = "Programming"
s[0:7]     # 'Program'      stop is EXCLUSIVE
s[:7]      # start defaults to 0
s[7:]      # stop defaults to len
s[-4:]     # last four
s[::2]     # every 2nd
s[::-1]    # reversed
s[5:100]   # clipped — slicing NEVER raises IndexError
```

## Methods (all return new strings)

| Group | Methods |
|---|---|
| Case | `upper() lower() title() capitalize() swapcase()` |
| Whitespace | `strip() lstrip() rstrip()` |
| Search | `find() rfind() index() count() startswith() endswith()` |
| Split/join | `split() rsplit() splitlines() join()` |
| Replace | `replace(old, new[, count])` |
| Tests | `isalpha() isdigit() isalnum() isspace() isupper() islower()` |
| Padding | `center() ljust() rjust() zfill()` |

- `find()` returns `-1` when absent; `index()` raises `ValueError`. Use `in` for a yes/no answer.
- `"12.5".isdigit()` is `False` — not a safe "is this a number" test.
- `.split()` (no argument) splits on any run of whitespace; `.split(" ")` splits on exactly one space.
- `join()` is called on the **separator** and requires every item to already be a string.

```python
", ".join(str(n) for n in [1, 2, 3])     # "1, 2, 3"
```

## Immutability in practice

```python
s = "hello"
s[0] = "H"          # TypeError
s = "H" + s[1:]     # rebuild
s = s.replace("h", "H")
s.upper()           # result thrown away — must be assigned
```

**Performance:** `+=` in a loop allocates a new string every iteration. Collect pieces in a list
and `join()` once — measurably faster, and the difference grows with size.

## Looping

```python
for ch in word: ...
for i, ch in enumerate(word): ...
[ch for ch in word if ch.lower() in "aeiou"]
"".join(reversed(word))
max(sentence.split(), key=len)
```

Everything known about looping over lists transfers, because a string is a sequence.

## Rules

1. Strings are immutable — methods return new strings.
2. Index from `0`; `-1` is last.
3. Slice `stop` is exclusive.
4. Slicing is safe out of range; indexing is not.
5. `[::-1]` reverses.
6. `len()` counts every character including spaces and newlines.
7. `find()` → `-1`; `index()` → `ValueError`.
8. `join()` needs all-string items.
9. `.split()` vs `.split(" ")` differ on irregular spacing.
10. Build in loops with a list + `join()`, not `+=`.

## Common mistakes

| Mistake | Result | Fix |
|---|---|---|
| `s[0] = "H"` | `TypeError` | `"H" + s[1:]` |
| `s.upper()` unassigned | Nothing changes | `s = s.upper()` |
| Expecting `s[0:3]` to include 3 | Off by one | `stop` is exclusive |
| `s[len(s)]` | `IndexError` | Last index is `len-1` |
| `", ".join([1,2])` | `TypeError` | `str()` each item |
| `"12.5".isdigit()` | `False` | `try: float()` |
| `"Yes" == "yes"` | `False` | `.lower()` both |
| `+=` in a long loop | Slow | `join()` |

**Reference:** [W3Schools — Strings](https://www.w3schools.com/python/python_strings.asp) ·
[Slicing](https://www.w3schools.com/python/python_strings_slicing.asp) ·
[String Methods](https://www.w3schools.com/python/python_ref_string.asp)
