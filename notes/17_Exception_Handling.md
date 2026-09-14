# 17 — Exception Handling

> Written notes. The runnable version with experiments and outputs is in
> [`notebooks/17_Exception_Handling.ipynb`](../notebooks/17_Exception_Handling.ipynb).

## Errors vs Exceptions

- **Syntax Errors (Parsing Errors)**: Detected by the Python parser before code execution begins (e.g., missing colons, invalid indentation). Code cannot run at all.
- **Exceptions**: Errors detected during execution (runtime). The code is syntactically valid, but an impossible or invalid operation occurred (e.g., dividing by zero, missing file, wrong type).

Unless handled, an uncaught exception abruptly terminates the program with a **traceback**.

---

## The Four Clauses: `try` / `except` / `else` / `finally`

```python
try:
    num = int(input("Enter number: "))
    result = 10 / num
except ValueError:
    print("Invalid input — must be an integer!")
except ZeroDivisionError:
    print("Cannot divide by zero!")
else:
    print(f"Success! Result is {result}")
finally:
    print("Cleanup complete. This always runs.")
```

### Flow of Execution

```
[ Enter try block ]
         |
    Error occurs?
    /           \
  YES            NO
  /                \
[ Run except ]    [ Run else ]
  \                /
   \              /
    [ Run finally ]
         |
    [ Continue ]
```

- **`try`**: Encapsulates code that might raise an exception.
- **`except SpecificException as e`**: Catches and recovers from a specific failure.
- **`else`**: Runs **only if** the `try` block completed without raising any exception. Keeps non-risky code out of the `try` block.
- **`finally`**: Runs **unconditionally** whether an error occurred or not, whether it was caught or not, and even if a `return` was hit. Ideal for closing files or network sockets.

---

## Common Built-in Exceptions

| Exception | Common Trigger | Example |
|---|---|---|
| `ValueError` | Valid type, invalid value | `int("abc")` |
| `TypeError` | Operation applied to inappropriate type | `"5" + 5` |
| `ZeroDivisionError` | Division or modulo by zero | `10 / 0` |
| `IndexError` | Sequence subscript out of range | `[1, 2][5]` |
| `KeyError` | Mapping key not found in dictionary | `{"a": 1}["b"]` |
| `FileNotFoundError` | File or directory does not exist | `open("ghost.txt")` |
| `AttributeError` | Attribute reference or assignment fails | `(10).append(5)` |
| `ImportError` / `ModuleNotFoundError` | Imported module or symbol does not exist | `import fake_lib` |
| `NameError` | Identifier not found in local/global scope | `print(undefined_var)` |

---

## Catching Multiple Exceptions

```python
# 1. Multiple separate except blocks (recommended — specific recovery per error):
try:
    ...
except ValueError as e:
    ...
except ZeroDivisionError as e:
    ...

# 2. Tuple of exceptions (shared handling):
try:
    ...
except (ValueError, TypeError) as e:
    print(f"Calculation error: {e}")

# 3. Catch all standard exceptions (use sparingly):
try:
    ...
except Exception as e:
    print(f"Unexpected error: {e}")
```

> [!WARNING]
> Never use a bare `except:` without an exception class. It catches `KeyboardInterrupt` (Ctrl+C) and `SystemExit`, preventing the user from stopping the script. Always catch `Exception` or specific subtypes.

---

## Raising Exceptions (`raise`)

Use `raise` to deliberately trigger an exception when program invariants fail, or re-raise an existing exception after logging it:

```python
def set_age(age):
    if age < 0:
        raise ValueError("Age cannot be negative")
    return age

# Re-raising inside except:
try:
    int("invalid")
except ValueError:
    print("Logged error.")
    raise                          # re-throws the same ValueError up the stack
```

---

## Rules

1. Only wrap the specific lines that might fail in a `try` block; avoid giant `try` blocks spanning hundreds of lines.
2. Catch specific exceptions (`ValueError`, `FileNotFoundError`) instead of catching broad `Exception`.
3. Never use bare `except:` — it intercepts `KeyboardInterrupt` (Ctrl+C) and `SystemExit`.
4. Use the `else` block for code that should execute only if the `try` block succeeded.
5. The `finally` block runs unconditionally, even if the `try` block executed `return`, `break`, or `continue`.
6. Inspect the exception object using `except SomeError as e:`.
7. Prefer Python's `with` statement for resource cleanup over manual `try...finally`.
8. Re-raise an exception using a bare `raise` statement inside an `except` block.
9. Custom exceptions should inherit from Python's built-in `Exception` class.
10. Follow the Python philosophy: *EAFP* ("Easier to Ask for Forgiveness than Permission") where appropriate, but handle anticipated failures gracefully.

---

## Common mistakes

| Mistake | Result | Fix |
|---|---|---|
| Bare `except:` | Traps `Ctrl+C` and prevents killing program | Use `except Exception:` |
| Hiding errors with `except: pass` | Silent failures; impossible to debug | Log or handle error: `print(e)` |
| Putting non-risky code in `try` | Masks bugs from other parts of the code | Move non-risky code into `else` |
| Catching parent class before child | Child `except` block becomes unreachable dead code | Put specific exceptions before parent classes |
| Relying on `finally` to suppress exceptions | Can accidentally swallow errors if `finally` returns | Avoid returning values from inside `finally` |
| Wrong exception type caught | Exception unhandled; program crashes | Check error traceback for exact exception name |

---

## Quick reference

```python
def safe_divide(a, b):
    try:
        val_a = float(a)
        val_b = float(b)
        result = val_a / val_b
    except (ValueError, TypeError) as e:
        print(f"Invalid input: {e}")
        return None
    except ZeroDivisionError:
        print("Error: cannot divide by zero.")
        return None
    else:
        print("Division successful.")
        return result
    finally:
        print("Done safe_divide call.")

print(safe_divide(10, 2))      # 5.0
print(safe_divide(10, 0))      # None
print(safe_divide("abc", 2))   # None
```

**References:** [W3Schools — Python Try Except](https://www.w3schools.com/python/python_try_except.asp) ·
[Python Docs — Errors and Exceptions](https://docs.python.org/3/tutorial/errors.html)
