# Python Fundamentals

**Eighteen Jupyter notebooks that work out the Python basics from first principles — with
experiments, observations, and the mistakes explained rather than hidden.**

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Notebooks](https://img.shields.io/badge/notebooks-18-success)]()
[![Outputs](https://img.shields.io/badge/outputs-pre--run-brightgreen)]()
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

---

## What this is

Most beginner Python material is a list of definitions. This is the opposite: each topic is
approached by **asking a question, running an experiment, and writing down what actually happened** —
including the results that were surprising.

Every notebook follows the same six-part structure:

| Section | What it contains |
|---|---|
| **Learning objectives** | What I should be able to do by the end |
| **Introduction** | The concept in plain language, and why it exists |
| **Detailed explanation** | Syntax, rules, behaviour, limitations |
| **Experiments** | Runnable code, each followed by a written observation |
| **Rules & common mistakes** | What to remember, and the traps with their fixes |
| **Practice tasks** | 10+ exercises, from understanding to application |

**All outputs are pre-run**, so every notebook can be read straight on GitHub without cloning
anything. Error cases are deliberately triggered and caught, so you can see exactly what `TypeError:
can only concatenate str (not "int") to str` looks like rather than just being told about it.

---

## The notebooks

| # | Topic | Notebook | Notes | A question it answers |
|---|---|---|---|---|
| 00 | Main Function | [📓](notebooks/00_Python_Main_Function.ipynb) | [📄](notes/00_Python_Main_Function.md) | Why write `if __name__ == "__main__":` in a language that doesn't need it? |
| 01 | Variables | [📓](notebooks/01_Variables.ipynb) | [📄](notes/01_Variables.md) | Why does changing `b` also change `a`? |
| 02 | print() | [📓](notebooks/02_Print_Statement.ipynb) | [📄](notes/02_Print_Statement.md) | Where does the space between printed values come from? |
| 03 | Comments | [📓](notebooks/03_Comments.ipynb) | [📄](notes/03_Comments.md) | Is `"""..."""` really a block comment? |
| 04 | Data Types | [📓](notebooks/04_Data_Types.ipynb) | [📄](notes/04_Data_Types.md) | Why is `0.1 + 0.2 != 0.3`? |
| 05 | User Input | [📓](notebooks/05_User_Input.ipynb) | [📄](notes/05_User_Input.md) | Why does my calculator print `1020` instead of `30`? |
| 06 | Strings | [📓](notebooks/06_Strings.ipynb) | [📄](notes/06_Strings.md) | Why can't I change one character of a string? |
| 07 | Concatenation | [📓](notebooks/07_String_Concatenation.ipynb) | [📄](notes/07_String_Concatenation.md) | Why is `"5" + 5` an error but `5 + 5.0` isn't? |
| 08 | Escape Characters | [📓](notebooks/08_Escape_Characters.ipynb) | [📄](notes/08_Escape_Characters.md) | Why did my Windows file path grow a tab character? |
| 09 | Type Casting | [📓](notebooks/09_Type_Casting.ipynb) | [📄](notes/09_Type_Casting.md) | Why does `round(2.5)` give `2`? |
| 10 | Operators | [📓](notebooks/10_Operators.ipynb) | [📄](notes/10_Operators.md) | Why is `-17 % 5` equal to `3`? |
| 11 | Operator Precedence | [📓](notebooks/11_Operator_Precedence.ipynb) | [📄](notes/11_Operator_Precedence.md) | Why is `-2 ** 2` equal to `-4`? |
| 12 | Lists | [📓](notebooks/12_Lists.ipynb) | [📄](notes/12_Lists.md) | Why does `[[0]*3]*3` change every row at once? |
| 13 | Random Module | [📓](notebooks/13_Random_Module.ipynb) | [📄](notes/13_Random_Module.md) | If it's random, why does the same seed give the same numbers? |
| 14 | OOPs | [📓](notebooks/14_OOPs.ipynb) | [📄](notes/14_OOPs.md) | Why does a second method definition overwrite the first instead of overloading it? |
| 15 | Encapsulation | [📓](notebooks/15_Encapsulation.ipynb) | [📄](notes/15_Encapsulation.md) | Can private variables really be accessed from outside a class in Python? |
| 16 | File Handling | [📓](notebooks/16_File_Handling.ipynb) | [📄](notes/16_File_Handling.md) | Why did opening a file with `"w"` delete everything before writing anything? |
| 17 | Exception Handling | [📓](notebooks/17_Exception_Handling.ipynb) | [📄](notes/17_Exception_Handling.md) | When should code go in the `else` block instead of inside the `try` block? |

📓 runnable notebook · 📄 condensed written notes

---

## Bonus: Regular Expressions (Coursera)

| Notebook | What it covers |
|---|---|
| [`Coursera_Intro_to_Data_Science/Regular_Expressions.ipynb`](Coursera_Intro_to_Data_Science/Regular_Expressions.ipynb) | Python's `re` module — `search`, `split`, `findall`, `finditer`; patterns and character classes; quantifiers; groups and named groups; look-ahead assertions; verbose mode; worked examples that pull data out of a Wikipedia article and extract hashtags from New York Times health tweets |

This is the regex lecture from **Course 1** (*Introduction to Data Science in Python*) of the
University of Michigan's *Applied Data Science with Python* specialization on Coursera. It sits in its
own folder because it's a course lecture notebook, not one of the 18 experiment-style notebooks above,
and it has no matching `notes/` file.

> The lecture reads `datasets/ferpa.txt`, `datasets/buddhist.txt` and `datasets/nytimeshealth.txt`
> from the Coursera environment. Those text files aren't redistributed here, but the notebook is saved
> with its outputs so it can be read on GitHub as it is.

---

## Some things I worked out along the way

A few findings from the experiments that changed how I write Python:

**A variable is a name bound to an object, not a box holding a value.**
That one sentence explains aliasing (`b = a` then mutating `b`), re-typing (`x = 4` then
`x = "four"`), and shadowing (`list = [1,2]` breaking `list("abc")`) all at once — three "special
cases" that turn out to be one rule. *(notebook 01)*

**Precedence bugs don't crash.** Every other topic fails loudly with a traceback. `a + b + c / 3`
returns a perfectly valid wrong answer, and `age >= 18 and has_id or is_member` grants access to a
17-year-old. This is why the practical conclusion is "parenthesise anything a reader would have to
look up", not "memorise the table". *(notebook 11)*

**Python converts implicitly only when there is exactly one sensible answer.** `int + float` has
one answer, so it's automatic. `"5" + 5` has two, so it's a `TypeError`. `int(3.7)` has two, so
Python picks truncation and provides `round()` for the other. Once that clicked, the conversion
rules stopped feeling arbitrary. *(notebooks 04, 09)*

**`[[0]*3]*3` is almost always a bug.** `*` on a list of lists copies the *references*, so all
three rows are the same object and `grid[0][0] = 1` changes the whole column. `[[0]*3 for _ in
range(3)]` evaluates a fresh row each time. *(notebook 12)*

**Short-circuiting is a feature to rely on, not an optimisation detail.** It's the entire mechanism
behind `if items and items[0] == x`, and it's why `and`/`or` return one of their *operands* rather
than a boolean — which is what makes `name or "Guest"` idiomatic. *(notebook 10)*

**`repr()` is the debugging tool for invisible characters.** Every baffling `"yes" != "yes"`
comparison turns out to be a trailing `\n`, and `print()` will never show it to you. *(notebook 08)*

**Python does not overload methods by signature — the last definition wins.** Unlike Java or C++, defining `def add(self, a, b)` and then `def add(self, a, b, c)` in the same class simply replaces the function object in the class namespace. In Python, flexible signatures are handled with default arguments or `*args`. *(notebook 14)*

**Private in Python is an advisory convention, not an impenetrable wall.** Double leading underscores (`__balance`) trigger name mangling (`_Account__balance`) primarily to avoid accidental clashes during inheritance, but the value is still readable via the mangled name. `@property` gives clean getter and setter encapsulation with natural attribute syntax. *(notebook 15)*

**`"w"` mode truncates before you write a single character.** The instant a file is opened with `"w"`, its content is wiped clean. If you need to append without erasing, `"a"` is mandatory. Furthermore, using `with open(...)` guarantees closure even if an exception interrupts midway. *(notebook 16)*

**The `else` clause in `try`/`except` keeps non-risky code out of the danger zone.** Only code likely to fail belongs inside `try`; dependent follow-up code belongs in `else` so unrelated bugs aren't accidentally masked by your exception handlers. *(notebook 17)*

---

## Running these yourself

```bash
git clone https://github.com/Yugalpoudel07/Python_Fundamentals.git
cd Python_Fundamentals
pip install -r requirements.txt
jupyter notebook
```

No third-party libraries are used in any notebook — everything runs on the standard library, so
`jupyter` is the only requirement. Python 3.8 or newer (f-strings with `=` need 3.8).

**A note on notebook 05 (User Input):** a live `input()` call would freeze a notebook waiting for a
keyboard, so that notebook's first cell replaces `input` with a scripted stand-in that reads from a
list of canned answers and echoes them like a terminal. Delete that one cell and every example
becomes genuinely interactive — nothing else changes.

**A note on notebook 00:** it writes a few small `.py` files to the working directory to demonstrate
the difference between running and importing a module. They're listed in `.gitignore`.

---

## Repository layout

```
Python_Fundamentals/
├── notebooks/          18 Jupyter notebooks, outputs included
│   ├── 00_Python_Main_Function.ipynb
│   ├── 01_Variables.ipynb
│   └── ...
├── notes/              18 condensed Markdown revision notes
│   ├── 00_Python_Main_Function.md
│   └── ...
├── Coursera_Intro_to_Data_Science/
│   └── Regular_Expressions.ipynb   bonus: regex lecture notebook
├── handwritten notes/  handwritten PDF notes
│   ├── Python_Fundamentals.pdf
│   ├── Python-OOPS_concept.pdf
│   └── Encapsulation and Data Hiding in python OOP.pdf
├── requirements.txt
├── LICENSE
└── README.md
```

The `notes/` files are the quick-reference version: definitions, syntax tables, rules and mistake
tables without the experiments. Useful for revision once the notebook has been worked through.
The `handwritten notes/` PDFs are my own hand-written summaries of the fundamentals, OOP concepts,
and encapsulation / data hiding.

---

## References

The topic coverage and terminology follow the [W3Schools Python
Tutorial](https://www.w3schools.com/python/), which was the primary reference throughout. Every
notebook links the specific pages it draws on in its closing section.

All explanations, examples, experiments and observations in this repository are original — written
while working through the material, not copied from it. Where an experiment produced a result I
didn't expect, that's recorded as an observation rather than smoothed over.

Additional references consulted: the [Python Standard
Library](https://docs.python.org/3/library/) documentation and [PEP 8](https://peps.python.org/pep-0008/).

---

## Related repositories

Part of my data-science learning series:

| Repository | Focus |
|---|---|
| **Python_Fundamentals** | *(this repo)* |
| [Numpy_For_Data_Science](https://github.com/Yugalpoudel07/Numpy_For_Data_Science) | NumPy arrays, ufuncs, broadcasting, fancy indexing |
| [Pandas_For_Data_Science](https://github.com/Yugalpoudel07/Pandas_For_Data_Science) | pandas from `Series` to real-world data cleaning |
| [Matplotlib_and_Seaborn_For_Data_Science](https://github.com/Yugalpoudel07/Matplotlib_and_Seaborn_For_Data_Science) | Data visualization with Matplotlib and Seaborn |

---

## License

[MIT](LICENSE) — use these freely for learning or teaching.
