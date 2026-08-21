# 08 — Escape Characters

> Written notes. Runnable version: [`notebooks/08_Escape_Characters.ipynb`](../notebooks/08_Escape_Characters.ipynb).

## The problem they solve

A string is delimited by quotes, so a quote *inside* the text is ambiguous — Python would close the
string early. And some characters cannot be typed at all (a newline would end the source line).

The escape character `\` says: **the next character is not what it normally means.** One backslash,
two jobs — cancelling a special meaning (`\"`), and adding one (`\n`).

## The sequences

| Sequence | Meaning |
|---|---|
| `\'` | single quote |
| `\"` | double quote |
| `\\` | one literal backslash |
| `\n` | newline |
| `\t` | tab |
| `\r` | carriage return |
| `\b` | backspace |
| `\f` `\v` `\0` | form feed, vertical tab, null |
| `\ooo` | octal value |
| `\xhh` | hex value |
| `\uXXXX` | Unicode code point |
| `\N{NAME}` | Unicode by name |

**Each is ONE character**, however many keys you press: `len("\n") == 1`, `len("\\") == 1`.

## Quotes inside strings — three strategies

```python
"She said \"hello\""       # 1. escape the matching quote
'She said "hello"'         # 2. use the other delimiter — cleanest
"""She said "it's" fine""" # 3. triple quotes handle both
```

Escaping is only needed when the quote matches the delimiter you chose. Choosing the delimiter to
suit the content beats escaping.

## The backslash itself

```python
"C:\\Users\\yugal"     # correct
"C:\temp\new_folder"   # NO ERROR — \t became a tab, \n a newline. Silent corruption.
"C:\Users\name"        # SyntaxError — \U starts a Unicode escape needing 8 hex digits
```

Two different failure modes from the same omission. The silent one is far more dangerous.

## Raw strings

```python
r"C:\path\to\file"        # escape processing off
r"\d{4}-\d{2}-\d{2}"      # the right way to write a regex pattern
r"path\"                  # SyntaxError — cannot END in a single backslash
r"path" + "\\"            # workaround
```

Use raw strings wherever backslashes are **data** rather than instructions: Windows paths and
regular expressions.

## `repr()` reveals what `print()` hides

```python
text = "yes\n"
print(text)          # looks like "yes"
print(repr(text))    # 'yes\n'  <- the culprit in a failed comparison
print(f"{text!r}")   # same, inside an f-string
```

This is the tool for every invisible-character bug.

## `\t` is not "n spaces"

`\t` jumps to the **next tab stop** (usually every 8 columns), so column alignment wobbles with
content length. For real tables use fixed-width f-strings (`f"{name:<12}"`). `\t` is right for
quick output and for generating TSV files.

## Rules

1. `\` changes the meaning of the next character.
2. Each escape sequence is one character.
3. `\\` produces one backslash.
4. `\'` / `\"` only needed when matching the delimiter.
5. Triple quotes preserve real newlines.
6. `r"..."` disables escape processing.
7. A raw string still cannot end in a single backslash.
8. Unknown escapes like `\d` still work but warn (`DeprecationWarning` ≤3.11, `SyntaxWarning` from
   3.12) and will eventually be an error.
9. `repr()` / `!r` shows escapes.
10. `\t` moves to the next tab stop.

## Common mistakes

| Mistake | Result | Fix |
|---|---|---|
| `"C:\new\table"` | Silent corruption | `r"C:\new\table"` |
| `"She said "hi""` | `SyntaxError` | Escape or swap delimiters |
| `print("\")` | `SyntaxError` | `print("\\")` |
| `r"C:\path\"` | `SyntaxError` | `r"C:\path" + "\\"` |
| `\t` for table alignment | Columns wobble | f-string widths |
| Hidden `\n` in a comparison | Fails mysteriously | `.strip()`, check with `repr()` |
| `"\d"` for regex | Warns, fragile | `r"\d"` |

**Reference:** [W3Schools — Escape Characters](https://www.w3schools.com/python/gloss_python_escape_characters.asp)
