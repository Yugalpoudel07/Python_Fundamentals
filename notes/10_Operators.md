# 10 — Operators

> Written notes. Runnable version: [`notebooks/10_Operators.ipynb`](../notebooks/10_Operators.ipynb).

## The seven categories

| Category | Operators |
|---|---|
| Arithmetic | `+ - * / // % **` |
| Assignment | `= += -= *= /= //= %= **= &= \|= ^= >>= <<=` |
| Comparison | `== != > < >= <=` |
| Logical | `and or not` |
| Identity | `is`, `is not` |
| Membership | `in`, `not in` |
| Bitwise | `& \| ^ ~ << >>` |

Recurring theme: **the same operator means different things depending on operand types.**

## Arithmetic

```python
17 / 5      # 3.4    always a float
17 // 5     # 3      floor division
17 % 5      # 2      remainder
17 ** 2     # 289
```

**Negative numbers:** `//` floors (rounds towards −∞), and `%` takes the **sign of the divisor**.

```python
-17 // 5    # -4   (not -3 — int(-17/5) would be -3)
-17 % 5     #  3   (not -2)
```

This differs from C/Java, and it is what makes `i % n` reliably produce a valid index.

Identity: `(a // b) * b + (a % b) == a`.

**Uses:** `n % 2` for even/odd, `n % 10` for the last digit, `n // 10` to drop it,
`s // 3600`, `(s % 3600) // 60`, `s % 60` for h:m:s, `i % len(x)` to cycle.

## Assignment

`x += 5` is shorthand for `x = x + 5` — **except for mutable objects**:

```python
a = [1,2,3]; b = a
a += [4]        # in-place extend — b sees it, a is b stays True
a = a + [5]     # builds a NEW list — b does not follow
```

## Comparison

Works on strings (alphabetically, by code point), lists and tuples (element by element).

```python
"Apple" < "apple"      # True  — uppercase sorts first
"10" < "9"             # True  — character by character!
[1,2,3] < [1,2,4]      # True
```

**Chained comparisons** read mathematically and evaluate the middle expression **once**:

```python
18 <= age <= 60        # not the same as (18 <= age) <= 60
0 < expensive() < 10   # expensive() called once
```

## Logical

`and`, `or`, `not` — and they **short-circuit**: the right operand may never be evaluated.

```python
len(items) > 0 and items[0] == "x"     # safe — no IndexError on an empty list
```

They return an **operand**, not a boolean:

```python
"" or "default"      # "default"   <- the classic default-value idiom
"a" and "b"          # "b"         (last truthy)
0 or 100             # 100
```

## `is` vs `==`

- `==` compares **values**; a class can define (and misrepresent) the answer.
- `is` compares **identity**; nothing can override it.

```python
a = [1,2,3]; b = [1,2,3]
a == b      # True
a is b      # False
x is None   # the ONE correct everyday use of `is`
```

Never use `is` for numbers or strings — CPython caches small ints (−5..256) and interns some
strings, so `256 is 256` may be `True` and `257 is 257` may not. That is an implementation detail.

## Membership

```python
"Py" in "Python"           # substring
92 in [88, 92]             # list
"name" in {"name": "Y"}    # dict -> searches KEYS
"Y" in d.values()          # for values
```

`in` on a set is O(1) (hash lookup); on a list it is O(n) (scans every item). On a million items
that is microseconds versus milliseconds.

## Bitwise

```python
12 & 10   # 8    AND     1100 & 1010
12 | 10   # 14   OR
12 ^ 10   # 6    XOR
~12       # -13  NOT     (~n == -(n+1))
12 << 1   # 24   left shift  (== *2)
12 >> 1   # 6    right shift (== //2)
```

Common use: permission flags packed in one integer (`perms = READ | WRITE`, test with
`perms & READ`). Note `&`/`|` do **not** short-circuit and are not substitutes for `and`/`or`.
On sets they mean intersection and union.

## Rules

1. `/` returns a float; `//` floors towards −∞.
2. `%` takes the sign of the divisor.
3. `**` is right-associative: `2**3**2 == 512`.
4. `+=` mutates mutables in place; `x = x + y` rebinds.
5. Comparisons chain and evaluate the middle once.
6. `and`/`or` short-circuit and return an operand.
7. `==` value, `is` identity — use `is` only with `None`.
8. `in` on a dict searches keys.
9. `in` on a set is O(1), on a list O(n).
10. Bitwise `&`/`|` are not `and`/`or`.

## Common mistakes

| Mistake | Result | Fix |
|---|---|---|
| `=` in a condition | `SyntaxError` | `==` |
| `x is 5` | Works by accident | `x == 5` |
| `10 / 3` expecting an int | `3.33` | `//` |
| `-7 // 2` expecting `-3` | `-4` | `int(-7/2)` |
| `2 ** 3 ** 2` expecting 64 | `512` | `(2**3)**2` |
| `a & b` for logic | No short-circuit | `and` |
| `"Yugal" in student_dict` | Checks keys | `.values()` |
| `x == None` | Can be faked | `x is None` |
| Dividing by zero | `ZeroDivisionError` | Guard with `and` |

**Reference:** [W3Schools — Operators](https://www.w3schools.com/python/python_operators.asp)
