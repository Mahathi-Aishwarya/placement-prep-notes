# DSA Lesson 1 (Python basics 1): running Python, variables, types, input/output, operators, if/else

**Why Python:** it is easy to read, it is used for DevOps scripting and automation, and it is accepted in nearly every campus coding test. You already have Python 3 inside your Ubuntu.

## 1. What Python is

Python is a **high-level, interpreted** language. *High-level* means it looks close to English. *Interpreted* means a program called the interpreter reads and runs your code line by line, with no separate compile step.

Check it: `python3 --version`.

## 2. Two ways to run Python

**A. Interactive mode (REPL)**: type `python3`, then type code and see results at once. Leave with `exit()` or Ctrl+D. Great for trying small things.

**B. Script file**: save code in a `.py` file and run it.

```
cd ~/devops-lab
mkdir python
cd python
nano hello.py
```
Type `print("Hello, Anita")` inside nano. Then **Ctrl+O** (save), **Enter** (confirm name), **Ctrl+X** (exit). Run it:
```
python3 hello.py
```

## 3. print()

```python
print("Hello", "World", sep="-")     # Hello-World
print("a", end=" "); print("b")      # a b
name = "Anita"; age = 20
print(f"{name} is {age}")            # Anita is 20
```
- `sep` sets what goes **between** items (default is a space).
- `end` sets what goes **after** the output (default is a new line).
- **f-string:** put `f` before the quotes and variables inside `{ }`.
- `#` starts a comment.

## 4. Variables

A variable is a **name that points to a value**. You do not declare a type. Python decides (**dynamic typing**).

```python
count = 5
price = 99.5
name = "Anita"
```
**Naming rules:** letters, digits and underscore; cannot start with a digit; case-sensitive (`Age` and `age` differ); cannot be a keyword (`if`, `for`, `class`...). **Style:** `snake_case` (`total_marks`).

**Multiple assignment and swap:**
```python
a, b = 3, 7
a, b = b, a        # swaps; now a is 7 and b is 3
```

## 5. Data types

| Type | Meaning | Example |
|---|---|---|
| `int` | Whole numbers (any size) | `7` |
| `float` | Decimal numbers | `7.5` |
| `str` | Text | `"hello"` |
| `bool` | `True` or `False` | `True` |
| `NoneType` | "Nothing" | `None` |

`type(x)` tells you the type: `type(7.0)` -> `<class 'float'>`.

**Conversion (casting):** `int("7") + 1` is `8`. `float("2.5") * 2` is `5.0`. `str(7) * 2` is `"77"`. `int(6.8)` is `6`: it **cuts off** the decimal part (it truncates toward zero, it does not round).

**Strings (first look):**
```python
s = "Anita"
s[0]       # 'A'  (first character; index starts at 0)
s[-1]      # 'a'  (last character)
s[1:4]     # 'nit' (from index 1 up to, but not including, 4)
len(s)     # 5
s.upper()  # 'ANITA'
s.lower()  # 'anita'
s.replace("a", "A")   # 'AnitA'
"ab" + "cd"  # 'abcd'  (joins)
"ab" * 2     # 'abab'  (repeats)
```

**Truthiness:** these are **False**: `0`, `0.0`, `""` (empty string), `None`, empty list. Everything else is **True**. `bool(0)` is `False`; `bool("hi")` is `True`. Also, `True` behaves like `1` and `False` like `0`.
