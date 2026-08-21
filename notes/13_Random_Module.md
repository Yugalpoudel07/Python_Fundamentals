# 13 — The `random` Module

> Written notes. Runnable version: [`notebooks/13_Random_Module.ipynb`](../notebooks/13_Random_Module.ipynb).

## Importing a module

`random` is in the **standard library** — no installation, just an import.

```python
import random                    # 1. whole module — clearest
from random import randint       # 2. specific names
import random as rnd             # 3. alias
# from random import *           # 4. avoid — hides origins, can shadow your names
```

## Pseudo-randomness and the seed

`random` runs a deterministic algorithm (the Mersenne Twister) from a starting value called the
**seed**. The output looks random and is fine for games and simulations, but it is fully
reproducible:

```python
random.seed(42)
[random.randint(1,100) for _ in range(5)]    # same list every time, on every machine
```

That reproducibility is a feature: it makes simulations repeatable and bugs re-runnable.

⚠️ **Never use `random` for passwords, tokens, OTPs or keys.** Anyone who learns the seed
reproduces every value. Use the `secrets` module, which draws on the OS entropy source.

## Floats

```python
random.random()             # 0.0 <= x < 1.0   (never exactly 1.0)
random.uniform(1, 10)       # any float in the range
random.triangular(0, 10, 9) # biased towards a mode
random.gauss(50, 10)        # normal distribution (mu, sigma)
low + random.random()*(high-low)    # manual scaling
```

## Integers

```python
random.randint(1, 6)        # INCLUSIVE of both ends — right for a die
random.randrange(1, 6)      # EXCLUSIVE of stop — right for an index
random.randrange(0, 20, 5)  # with a step
random.randrange(len(lst))  # the safe way to pick an index
random.getrandbits(4)       # 0..15
```

The inclusive/exclusive difference is the same as slicing, and mixing them up gives an intermittent
off-by-one that is hard to find.

## Choosing from a sequence

| Call | Behaviour |
|---|---|
| `choice(seq)` | one item |
| `choices(seq, k=n)` | `n` items **with** replacement (repeats possible) |
| `choices(seq, weights=[...], k=n)` | weighted |
| `sample(seq, k)` | `k` items **without** replacement |

```python
random.sample(students, 3)              # three DIFFERENT students
random.choices(["win","lose"], weights=[1,9], k=10)
random.choice([])                       # IndexError
random.sample(seq, k > len(seq))        # ValueError
```

## Shuffling

```python
random.shuffle(deck)                    # IN PLACE, returns None
shuffled = random.sample(deck, len(deck))   # a shuffled COPY
random.shuffle("abc")                   # TypeError — needs a mutable sequence
```

Same in-place convention as `list.sort()` — and the same trap:
`deck = random.shuffle(deck)` destroys the deck.

## Simulation

```python
flips = random.choices(["H","T"], k=100000)
flips.count("H") / len(flips)           # converges on 50%

totals = [random.randint(1,6) + random.randint(1,6) for _ in range(100000)]
# 7 is most common: six ways of making it vs one way of making 2
```

## Rules

1. Standard library — `import random`.
2. `random()` is `[0.0, 1.0)`.
3. `randint(a,b)` includes `b`; `randrange(a,b)` excludes it.
4. `choice` one item; `choices` `n` with replacement.
5. `sample` without replacement; raises if `k > len`.
6. `shuffle` is in place and returns `None`.
7. `sample(x, len(x))` gives a shuffled copy.
8. `seed(n)` makes the sequence reproducible.
9. `weights=` gives weighted probabilities.
10. **Use `secrets` for anything security related.**

## Common mistakes

| Mistake | Result | Fix |
|---|---|---|
| Forgetting `import random` | `NameError` | Import it |
| Naming your file `random.py` | Shadows the module | Rename it |
| `deck = random.shuffle(deck)` | `deck` becomes `None` | Call on its own line |
| `randint(0, len(lst))` for an index | Can return `len(lst)` | `randrange(len(lst))` |
| `sample(lst, k)` with `k > len` | `ValueError` | Check the length |
| `choice([])` | `IndexError` | `if lst:` |
| Expecting `choice` not to repeat | It has replacement | `sample` |
| Reseeding inside a loop | Same value every time | Seed once |
| `random` for a password | Predictable | `secrets` |

**Reference:** [W3Schools — Random Module](https://www.w3schools.com/python/module_random.asp) ·
[Modules](https://www.w3schools.com/python/python_modules.asp)
