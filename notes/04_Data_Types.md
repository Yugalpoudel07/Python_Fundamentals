# 04 — Data Types

> Written notes. Runnable version: [`notebooks/04_Data_Types.ipynb`](../notebooks/04_Data_Types.ipynb).

## Why types matter

Every value in Python is an object, and every object has a type. The type decides which operations
are legal and what they *mean*: `+` adds two ints, joins two strings, and is an error across the two.

Python is **dynamically typed** (a variable does not commit to a type) but **strongly typed** (it
never silently pretends a string is a number). Those are different things, and the combination is
why type errors appear at runtime rather than being impossible.

## The built-in types

| Category | Types | Example |
|---|---|---|
| Text | `str` | `"hello"` |
| Numeric | `int`, `float`, `complex` | `10`, `2.5`, `3+4j` |
| Sequence | `list`, `tuple`, `range` | `[1,2]`, `(1,2)`, `range(3)` |
| Mapping | `dict` | `{"a": 1}` |
| Set | `set`, `frozenset` | `{1,2}` |
| Boolean | `bool` | `True` |
| Binary | `bytes`, `bytearray`, `memoryview` | `b"abc"` |
| None | `NoneType` | `None` |

## Setting a type

```python
x = 20              # implicit — the literal decides
x = int("20")       # explicit — the constructor decides
```

Constructors: `int() float() str() bool() list() tuple() set() dict() frozenset() complex()`.

## Checking a type

```python
type(x)                 # exact class
isinstance(x, int)      # class OR subclass — the safer check
isinstance(x, (int, str))
```

`isinstance(True, int)` is `True`: **`bool` is a subclass of `int`**, so `True == 1` and
`sum([True, False, True]) == 2` (a handy counting trick).

## The same operator, different meanings

| Expression | Result | Meaning |
|---|---|---|
| `3 + 4` | `7` | addition |
| `"3" + "4"` | `"34"` | concatenation |
| `[3] + [4]` | `[3, 4]` | list joining |
| `"ab" * 3` | `"ababab"` | repetition |
| `[0] * 3` | `[0,0,0]` | repetition |
| `{1,2} & {2,3}` | `{2}` | set intersection |
| `"2" + 3` | `TypeError` | no implicit text↔number conversion |

Python promotes numbers automatically (`int` → `float` → `complex`) because that is lossless and
unambiguous. It never converts between text and numbers, because there is no single right answer.

## Numbers

```python
10 / 3      # 3.333...  — / ALWAYS returns a float
10 // 3     # 3         — floor division
10 % 3      # 1         — remainder
10 / 5      # 2.0       — still a float
```

**Floats are approximations** (IEEE-754 binary):

```python
0.1 + 0.2 == 0.3          # False
math.isclose(0.1+0.2, 0.3)  # True — use this
Decimal("0.1") + Decimal("0.2")  # exact — use for money
```

## Mutable vs immutable

| Immutable | Mutable |
|---|---|
| `int` `float` `str` `tuple` `bool` `frozenset` `bytes` | `list` `dict` `set` `bytearray` |

"Immutable" means the *object* cannot change, not the variable. `s.upper()` builds a new string.
Only immutable (hashable) values can be dict keys or set members — which is exactly why a tuple can
be a key and a list cannot.

## Truthiness

Falsy: `0`, `0.0`, `""`, `[]`, `{}`, `()`, `set()`, `None`, `False`.
Everything else is truthy — **including the strings `"0"` and `"False"`**.

## Choosing a collection

| Type | Ordered | Changeable | Duplicates |
|---|---|---|---|
| `list` | yes | yes | yes |
| `tuple` | yes | no | yes |
| `set` | no | yes* | no |
| `dict` | yes | yes | no (keys) |

\* a set's items may be added/removed, but each item must itself be immutable.

## Rules

1. Everything is an object; every object has one type.
2. Variables are untyped; values are typed.
3. `type()` is exact; `isinstance()` accepts subclasses.
4. `bool` subclasses `int`.
5. `/` always gives a float; `//` floors.
6. Never compare floats with `==`.
7. Only hashable (immutable) values can be dict keys or set members.
8. Empty values are falsy; `"0"` and `"False"` are truthy.
9. Numeric types convert automatically; text never does.
10. Choosing the right collection removes work later.

## Common mistakes

| Mistake | Result | Fix |
|---|---|---|
| `"5" + 5` | `TypeError` | `int("5") + 5` |
| `0.1 + 0.2 == 0.3` | `False` | `math.isclose()` / `Decimal` |
| Assuming `10/2` is an int | `5.0` | `//` or `int()` |
| `bool("False")` | `True` | Compare explicitly |
| List as a dict key | `TypeError: unhashable` | Use a tuple |
| `type(x) == int` for a bool | Misses `True` acting as `1` | `isinstance` |
| Mutating a string in place | `TypeError` | Reassign the result |

**Reference:** [W3Schools — Data Types](https://www.w3schools.com/python/python_datatypes.asp) ·
[Numbers](https://www.w3schools.com/python/python_numbers.asp) ·
[Booleans](https://www.w3schools.com/python/python_booleans.asp)
