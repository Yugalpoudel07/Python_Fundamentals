# 09 — Type Casting and Type Conversion

> Written notes. Runnable version: [`notebooks/09_Type_Casting.ipynb`](../notebooks/09_Type_Casting.ipynb).

## Two kinds, distinguished by who decides

**Implicit** (coercion) — Python converts automatically, but only when the conversion is lossless
and unambiguous. In practice that means widening numbers:

```
bool -> int -> float -> complex
```

```python
True + 1        # 2      (int)
1 + 1.0         # 2.0    (float)
10 / 2          # 5.0    (/ always widens)
"5" + 5         # TypeError — never across the text boundary
```

**Explicit** (casting) — you call a constructor and accept responsibility, including any loss.

## The constructors

| Call | Accepts | Notes |
|---|---|---|
| `int(x)` | int, float, numeric string, bool | truncates floats **towards zero**; string must be a whole number |
| `float(x)` | int, float, numeric string, bool | accepts `"3"`, `"3.5"`, `"1e3"`, `"inf"` |
| `str(x)` | anything | never fails |
| `bool(x)` | anything | empty/zero → `False` |
| `list(x)` `tuple(x)` `set(x)` | any iterable | `set` drops duplicates and order |
| `dict(x)` | pairs or keywords | |

## `int()` truncates; `round()` rounds

```python
int(3.7)    # 3      towards zero
int(-3.7)   # -3     towards zero (math.floor(-3.7) is -4)
round(3.7)  # 4      nearest
round(2.5)  # 2      banker's rounding — exact halves go to the nearest EVEN
```

Banker's rounding avoids bias when summing many values.

## When string conversion fails

| Input | `int()` | `float()` |
|---|---|---|
| `"42"` | `42` | `42.0` |
| `"3.5"` | `ValueError` | `3.5` |
| `"  7  "` | `7` | `7.0` — whitespace is stripped |
| `""` | `ValueError` | `ValueError` |
| `"abc"` `"12abc"` | `ValueError` | `ValueError` |
| `"1,000"` | `ValueError` | `ValueError` |
| `"1e3"` | `ValueError` | `1000.0` |
| `None` | **`TypeError`** | `TypeError` |

`float()` is the more permissive parser, so `int(float(x))` is the two-step route for a decimal
string. Catch **both** `ValueError` and `TypeError`.

## Safe conversion

```python
def to_int(value, default=None):
    try:
        return int(value)
    except (ValueError, TypeError):
        return default
```

## Conversion changes results

```python
int(sum([10.6, 20.4, 30.5]))        # 61  — one truncation
sum(int(v) for v in [...])          # 59  — errors accumulate
```

**Convert early for validation, late for calculation.**

And it changes comparisons:

```python
"10" > "9"          # False — string comparison, character by character
sorted(["10","9"])              # ['10', '9']
sorted(["10","9"], key=int)     # ['9', '10']
1 == 1.0            # True   (numeric types compare by value)
1 == True           # True   (bool IS an int)
"1" == 1            # False  — no implicit conversion, and no error either
```

## Collections

```python
list(set(data))                 # dedupe — order lost
list(dict.fromkeys(data))       # dedupe — first-seen order kept
"".join(list("hello"))          # round trip
```

## Rules

1. Implicit conversion only widens numbers.
2. Never implicit between text and numbers.
3. `int()` truncates towards zero; `round()` goes to nearest.
4. `round()` uses banker's rounding on exact halves.
5. `int("3.5")` raises — use `int(float("3.5"))`.
6. `int()`/`float()` ignore surrounding whitespace.
7. `str()` never fails.
8. `bool()` is `False` only for empty/zero — `bool("False")` is `True`.
9. `int(None)` is a `TypeError`, not `ValueError`.
10. Numeric strings compare as text.

## Common mistakes

| Mistake | Result | Fix |
|---|---|---|
| `int("3.5")` | `ValueError` | `int(float("3.5"))` |
| Expecting `int(3.7)` to round | `3` | `round(3.7)` |
| `int("abc")` unguarded | Crash | `try/except ValueError` |
| Catching only `ValueError` | `int(None)` still crashes | Catch `TypeError` too |
| `bool("False")` | `True` | Compare explicitly |
| Sorting numeric strings | `"10" < "9"` | `key=int` |
| Casting before summing | Accumulated error | Sum first, cast last |
| `int("1,000")` | `ValueError` | `.replace(",", "")` first |
| `list(set(x))` for order | Arbitrary order | `list(dict.fromkeys(x))` |

**Reference:** [W3Schools — Casting](https://www.w3schools.com/python/python_casting.asp)
