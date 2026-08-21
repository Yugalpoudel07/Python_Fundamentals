# 12 — Lists

> Written notes. Runnable version: [`notebooks/12_Lists.ipynb`](../notebooks/12_Lists.ipynb).

## Definition

List items are **ordered**, **changeable**, and **allow duplicates**. Everything else follows:

- *Ordered* → positions, indexing, slicing.
- *Changeable* (mutable) → replace, add and remove in place.
- *Duplicates allowed* → unlike a set.

## Creating

```python
[]                       list()
[88, 92, 79]             ["a", 20, 3.5, True, None, [1,2]]   # mixed types fine
[[1,2],[3,4]]            # nested
list("Python")           # ['P','y','t','h','o','n']
list(range(1,6))         # [1,2,3,4,5]
[0] * 5                  # [0,0,0,0,0]
[n*n for n in range(5)]  # comprehension
```

## Access

```
 marks  =  88   92   79   95   68
 index      0    1    2    3    4
 negative  -5   -4   -3   -2   -1
```

```python
marks[0]     marks[-1]     marks[1:4]     marks[::2]     marks[::-1]
grid[1][2]                # nested
marks[10]                 # IndexError
marks[3:99]               # fine — slices never raise
```

## Changing

```python
fruits[1] = "kiwi"           # one item
fruits[1:3] = ["a","b","c"]  # slice assignment — CAN change the length
```

## Adding

| Method | Effect |
|---|---|
| `append(x)` | adds **one** item, whatever it is |
| `extend(iterable)` | adds **each item** of the iterable |
| `insert(i, x)` | inserts at position `i` (clamped, no error) |
| `a + b` | builds a **new** list |

```python
a.append([5,6])     # [.., [5,6]]   one nested item
b.extend([5,6])     # [.., 5, 6]    two items
b.extend("ab")      # [.., 'a','b'] strings are iterable!
```

## Removing

| Method | Removes | Returns | Raises |
|---|---|---|---|
| `remove(value)` | first match by value | `None` | `ValueError` |
| `pop(index)` | by position (default last) | **the item** | `IndexError` |
| `del lst[i]` / `del lst[a:b]` | by position or slice | — | `IndexError` |
| `clear()` | everything | `None` | — |

`pop` is the only one that hands the item back — which is why it builds stacks and queues.

## Never modify a list while iterating it

```python
for n in nums:
    if n % 2 == 0:
        nums.remove(n)     # BUG — items get skipped
```

The loop keeps an index while `remove()` shifts items left. Fixes:

```python
nums = [n for n in nums if n % 2 != 0]     # comprehension — preferred
for n in nums[:]: ...                      # iterate over a copy
```

## Sorting, reversing, searching

```python
sorted(marks)               # NEW list
marks.sort()                # in place, returns None
marks.sort(reverse=True)
marks.reverse()             # flips order, does NOT sort
sorted(words, key=str.lower)
sorted(students, key=lambda s: s[1], reverse=True)
max(words, key=len)
marks.index(92)             # ValueError if absent
marks.count(92)
92 in marks
```

`sorted([1, "two"])` raises `TypeError` — types must be comparable.

## Copying — the big trap

```python
b = a                # NOT a copy — a second name for the same list
b = a.copy()         # shallow copy (also a[:] or list(a))
b = copy.deepcopy(a) # for nested lists
```

```python
grid = [[0]*3]*3       # BUG — three references to ONE row
grid[0][0] = 1         # every row changes
grid = [[0]*3 for _ in range(3)]   # correct
```

This is the single most valuable thing in the topic.

## Looping and comprehensions

```python
for m in marks: ...
for i, m in enumerate(marks, start=1): ...
for n, m in zip(names, marks): ...

[m + 5 for m in marks]
[m for m in marks if m >= 85]
[[i*j for j in range(3)] for i in range(3)]
```

## Built-ins that make lists powerful

```python
len sum max min sorted reversed any all
sum(marks)/len(marks)                  # average
any(m > 90 for m in marks)
all(m > 60 for m in marks)
sum(1 for m in marks if m >= 40)       # count matching
```

## Rules

1. Ordered, changeable, duplicates allowed.
2. Index from `0`; `-1` is last.
3. Slice `stop` exclusive; slicing never raises, indexing does.
4. `append` one item; `extend` each item.
5. `remove` by value; `pop` by position and returns it.
6. `.sort()` returns `None`; `sorted()` returns a new list.
7. `.reverse()` flips without sorting.
8. `b = a` shares; use `.copy()`, `[:]` or `list()`.
9. Nested lists need `deepcopy`; `[[0]*3]*3` shares rows.
10. Never add or remove while iterating.

## Common mistakes

| Mistake | Result | Fix |
|---|---|---|
| `marks = marks.sort()` | `marks` becomes `None` | `marks.sort()` alone |
| `lst[len(lst)]` | `IndexError` | Last index is `len-1` |
| `append([1,2])` for two items | One nested list | `extend` |
| `extend("ab")` for one item | Two characters | `append` |
| `remove()` on a missing value | `ValueError` | Check with `in` |
| `pop()` on an empty list | `IndexError` | `if lst:` |
| `b = a` then mutating | `a` changes | `.copy()` |
| `[[0]*3]*3` | Shared rows | Comprehension |
| Removing while looping | Items skipped | Comprehension or `lst[:]` |

**Reference:** [W3Schools — Lists](https://www.w3schools.com/python/python_lists.asp) ·
[List Methods](https://www.w3schools.com/python/python_lists_methods.asp) ·
[Copy Lists](https://www.w3schools.com/python/python_lists_copy.asp)
