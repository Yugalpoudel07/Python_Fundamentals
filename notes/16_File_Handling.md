# 16 — File Handling

> Written notes. The runnable version with experiments and outputs is in
> [`notebooks/16_File_Handling.ipynb`](../notebooks/16_File_Handling.ipynb).

## Opening and Closing Files

Python interacts with files via the built-in `open()` function, which returns a file object stream.

```python
f = open("sample.txt", "w")      # open for writing (creates or truncates)
f.write("Hello, World!\n")
f.close()                         # always close manual file handles!
```

---

## The `with open(...)` Context Manager

Manual file handling requires an explicit `f.close()`. If an exception occurs before `close()`, the file descriptor remains open.
The **context manager** (`with` statement) guarantees the file will be closed immediately when the block exits — even if an exception occurs.

```python
with open("sample.txt", "r") as f:
    content = f.read()
# f is automatically and safely closed here!
print(f.closed)                  # True
```

---

## File Access Modes

| Mode | Operation | Creates File? | Truncates Existing? | Pointer Start |
|---|---|---|---|---|
| `'r'` | Read (default) | No (`FileNotFoundError`) | No | Start |
| `'w'` | Write | Yes | **Yes** (erases entire file!) | Start |
| `'a'` | Append | Yes | No (preserves content) | End |
| `'x'` | Exclusive create | Yes | Fails if exists (`FileExistsError`) | Start |
| `'r+'`| Read and write | No (`FileNotFoundError`) | No | Start |
| `'w+'`| Write and read | Yes | **Yes** (erases entire file!) | Start |
| `'a+'`| Append and read | Yes | No | End |

Append mode flag:
- `'t'`: Text mode (default, handles strings, newline translation).
- `'b'`: Binary mode (for images, audio, bytes, e.g. `'rb'`, `'wb'`).

---

## Reading Methods

```python
with open("sample.txt", "r") as f:
    text = f.read()         # reads entire file as one str
    text_10 = f.read(10)    # reads at most 10 characters

with open("sample.txt", "r") as f:
    line = f.readline()     # reads ONE line (including trailing \n)

with open("sample.txt", "r") as f:
    lines = f.readlines()   # reads ALL lines into a list of strings: ['line1\n', 'line2\n']

# The memory-efficient way to iterate large files:
with open("sample.txt", "r") as f:
    for line in f:          # streams line by line without loading entire file
        print(line.strip())
```

---

## File Pointers: `tell()` and `seek()`

- `f.tell()`: Returns the current position of the file pointer (in bytes).
- `f.seek(offset, whence=0)`: Moves the file pointer to a specific position.
  - `whence=0`: relative to file beginning (default).
  - `whence=1`: relative to current position (binary mode only).
  - `whence=2`: relative to file end (binary mode only).

```python
with open("sample.txt", "r") as f:
    print(f.tell())         # 0
    chunk = f.read(5)
    print(f.tell())         # 5
    f.seek(0)               # rewinds pointer back to start
    print(f.tell())         # 0
```

---

## Filesystem Operations (`os` and `os.path`)

Python's `os` and `os.path` modules manage file system metadata and structural changes:

```python
import os

path = "sample.txt"

# Inspection
os.path.exists(path)        # True if file or folder exists
os.path.isfile(path)        # True if regular file
os.path.isdir("folder")     # True if directory
os.path.getsize(path)       # size in bytes
os.path.abspath(path)       # full absolute system path
os.path.basename(path)      # filename only ("sample.txt")
os.path.dirname(path)       # folder name only
os.path.splitext(path)      # ('sample', '.txt')

# Management
os.makedirs("sub/dir", exist_ok=True)  # create folder hierarchy
os.rename("old.txt", "new.txt")         # rename / move
os.remove("new.txt")                    # delete file
os.rmdir("empty_folder")                # delete empty directory
```

---

## Rules

1. Always prefer `with open(...) as f:` over manual `open()` and `close()`.
2. Mode `'w'` truncates the file immediately on opening; use `'a'` if you want to preserve existing content.
3. Reading in text mode converts platform line endings (`\r\n` to `\n` on Windows) unless `newline=''` is specified.
4. `read()` without arguments loads the whole file into RAM; use line loops (`for line in f:`) for large files.
5. `readline()` returns an empty string `""` only when reaching End-Of-File (EOF).
6. File pointers advance automatically as characters or bytes are read.
7. Use `os.path.join()` or `pathlib.Path` to build file paths portably across Windows, Linux, and macOS.
8. Non-text files (images, audio, zip) must be opened with `'rb'` or `'wb'`.
9. `seek(0)` rewinds the pointer to the beginning without needing to re-open the file.
10. `os.remove()` deletes files, never directories; use `os.rmdir()` or `shutil.rmtree()` for folders.

---

## Common mistakes

| Mistake | Result | Fix |
|---|---|---|
| Opening with `'w'` instead of `'a'` | Completely wipes existing file content | Use `'a'` to append |
| Forgetting `close()` when not using `with` | Data may stay buffered in RAM, file locked | Always use `with open(...) as f:` |
| Reading after EOF without `seek(0)` | Returns empty string `""` | Rewind pointer with `f.seek(0)` |
| `open("missing.txt", "r")` | `FileNotFoundError` | Verify with `os.path.exists()` or wrap in `try/except` |
| Opening binary file as text | `UnicodeDecodeError` | Add `'b'` flag: `'rb'` |
| Windows path `open("C:\notes\text.txt")` | `\n` treated as newline, `\t` as tab | Use raw strings `r"C:\notes\text.txt"` |
| `os.remove("folder/")` | `PermissionError` or `IsADirectoryError` | Use `os.rmdir()` or `shutil.rmtree()` |

---

## Quick reference

```python
# Write
with open("data.txt", "w", encoding="utf-8") as f:
    f.write("Line 1\nLine 2\n")

# Read safely
with open("data.txt", "r", encoding="utf-8") as f:
    for line_num, line in enumerate(f, start=1):
        print(f"{line_num}: {line.rstrip()}")

# Append
with open("data.txt", "a", encoding="utf-8") as f:
    f.write("Line 3\n")
```

**References:** [W3Schools — Python File Handling](https://www.w3schools.com/python/python_file_handling.asp) ·
[Python Docs — Reading and Writing Files](https://docs.python.org/3/tutorial/inputoutput.html#reading-and-writing-files)
