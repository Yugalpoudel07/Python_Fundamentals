# 11 — Operator Precedence

> Written notes. Runnable version: [`notebooks/11_Operator_Precedence.ipynb`](../notebooks/11_Operator_Precedence.ipynb).

## What it is

**Precedence** decides which operator binds tighter when several appear in one expression:
`2 + 3 * 4` is `14` because `*` binds tighter than `+`.

**Associativity** settles ties between operators of equal precedence. Nearly everything in Python
is left-to-right; `**` is the exception.

Why this topic matters more than it looks: precedence bugs **do not crash**. They compute a
perfectly valid wrong answer.

## The table, highest first

| Level | Operators | Associativity |
|---|---|---|
| 1 | `()` | — |
| 2 | `**` | **right** to left |
| 3 | `+x` `-x` `~x` (unary) | right to left |
| 4 | `*` `/` `//` `%` | left to right |
| 5 | `+` `-` | left to right |
| 6 | `<<` `>>` | left to right |
| 7 | `&` | left to right |
| 8 | `^` | left to right |
| 9 | `\|` | left to right |
| 10 | `==` `!=` `>` `<` `>=` `<=` `is` `is not` `in` `not in` | chained |
| 11 | `not x` | right to left |
| 12 | `and` | left to right |
| 13 | `or` | left to right |
| 14 | `if – else` (ternary) | — |
| 15 | `lambda` | — |
| 16 | `=` and augmented assignment | right to left |

**The shape to remember:**
`()` → `**` → unary → `* /` → `+ -` → comparisons → `not` → `and` → `or`

## The traps

### `**` is right-associative

```python
2 ** 3 ** 2      # 512   =  2 ** (3 ** 2)
(2 ** 3) ** 2    # 64
```

An eightfold error with no warning.

### `**` binds tighter than unary minus

```python
-2 ** 2      # -4    =  -(2 ** 2)
(-2) ** 2    #  4
2 ** -1      #  0.5  — on the RIGHT of **, unary minus binds first
```

Worse: `x = -3; x ** 2` gives `9`, but the literal `-3 ** 2` gives `-9`. Same formula, different
answers depending on how the number arrived.

### `and` binds tighter than `or`

```python
age >= 18 and has_id or is_member       # (A and B) or C  -> grants access to a 17-year-old
age >= 18 and (has_id or is_member)     # what was meant
```

The precedence bug with real consequences. **Always parenthesise `and` mixed with `or`.**

### Comparisons chain

```python
5 > 3 == True      # False!  =  (5 > 3) and (3 == True), and 3 != True
(5 > 3) == True    # True
```

Strong argument for writing `if x:` instead of `if x == True:`.

### Arithmetic before comparison before logic

```python
2 + 3 > 4        # (2+3) > 4
not 5 > 3        # not (5 > 3)
```

### Bitwise vs comparison

```python
x & 1 == 0       # parsed as x & (1 == 0)  -> almost always wrong
(x & 1) == 0     # "is x even?"
```

### The ternary sits very low

```python
1 + 2 if n > 3 else 99      # (1+2) if n>3 else 99
1 + (2 if n > 3 else 99)    # parenthesise it inside larger expressions
```

## The classic average bug

```python
a + b + c / 3        # only c is divided
(a + b + c) / 3      # correct
```

## Rules

1. Parentheses beat everything — and cost nothing at runtime.
2. `()` → `**` → unary → `* / // %` → `+ -` → comparisons → `not` → `and` → `or`.
3. `**` is right-associative.
4. `-2 ** 2 == -4`.
5. `2 ** -1 == 0.5`.
6. Everything else at the same level is left to right.
7. Arithmetic → comparison → logic.
8. `A and B or C` is `(A and B) or C`.
9. Comparisons chain.
10. Ternary and assignment sit near the bottom.

## Common mistakes

| Mistake | Result | Fix |
|---|---|---|
| `a + b + c / 3` | Only `c` divided | `(a+b+c)/3` |
| `-2 ** 2` | `-4` | `(-2) ** 2` |
| `2 ** 3 ** 2` | `512` | `(2**3)**2` |
| `A and B or C` for `A and (B or C)` | Wrong logic | Parenthesise |
| `not a == b` | `not (a == b)` | `a != b` |
| `x == True` | Fails for `x = 3` | `if x:` |
| `1 + 2 if c else 9` | `(1+2) if c else 9` | Parenthesise |
| `x & 1 == 0` | `x & (1 == 0)` | `(x & 1) == 0` |

**Practical conclusion:** do not memorise the table — parenthesise anything a reader would have to
look up.

**Reference:** [W3Schools — Operators](https://www.w3schools.com/python/python_operators.asp)
