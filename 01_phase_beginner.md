# Phase 1 — Beginner (Weeks 1–6)

> **Goal:** By the end of this phase you will write small, working Python programs confidently. You will understand every line of code in a 100-line script.

**Duration:** ~6 weeks | **Time budget:** ~80 hours total (~13 h/week) | **Prerequisites:** None

---

## Table of contents

1. [Environment setup](#1-environment-setup)
2. [Variables and data types](#2-variables-and-data-types)
3. [Operators and expressions](#3-operators-and-expressions)
4. [Strings](#4-strings)
5. [Lists, tuples, sets, dictionaries](#5-lists-tuples-sets-dictionaries)
6. [Control flow](#6-control-flow)
7. [Loops](#7-loops)
8. [Functions](#8-functions)
9. [Basic file handling](#9-basic-file-handling)
10. [Basic error handling](#10-basic-error-handling)
11. [Exercises](#exercises-beginner)
12. [Mini-projects](#mini-projects)
13. [Common mistakes](#common-beginner-mistakes)
14. [Phase 1 checklist](#phase-1-checklist)

---

## 1. Environment setup

**What you need:**
- Python 3.11+ from <https://www.python.org/downloads/> (check "Add Python to PATH" on Windows).
- **VS Code** with the official Python extension (free, fast, industry standard).
- A terminal (PowerShell, Windows Terminal, or Git Bash).

**Verify it works:**
```bash
python --version        # should print Python 3.11.x or higher
pip --version
```

**The REPL (Read-Eval-Print Loop):**
```bash
python
>>> 2 + 2
4
>>> print("hello")
hello
>>> exit()
```

The REPL is your scratchpad. Every time you're unsure how something works, **open the REPL and try it**.

---

## 2. Variables and data types

A **variable** is a name that points to a value. Python is **dynamically typed** — you do not declare a type; the type is attached to the value, not the name.

```python
name = "Ada"          # str
age = 36              # int
height = 1.72         # float
is_admin = True       # bool
nothing = None        # NoneType
```

Check a type at runtime:
```python
type(age)             # <class 'int'>
isinstance(age, int)  # True
```

**Convert between types:**
```python
int("42")             # 42
float("3.14")         # 3.14
str(99)               # "99"
bool("")              # False (empty string is falsy)
bool("hi")            # True
```

**Real-world use:** reading user input is always a string — you must convert:
```python
age = int(input("Age: "))
```

---

## 3. Operators and expressions

| Category | Operators |
|----------|-----------|
| Arithmetic | `+  -  *  /  //  %  **` |
| Comparison | `==  !=  <  >  <=  >=` |
| Logical | `and  or  not` |
| Assignment | `=  +=  -=  *=  /=  //=  %=` |
| Membership | `in`, `not in` |
| Identity | `is`, `is not` |

Two divisions: `/` returns a float, `//` is floor division.
```python
7 / 2    # 3.5
7 // 2   # 3
7 % 2    # 1  (remainder)
2 ** 10  # 1024 (power)
```

**Equality vs identity:**
```python
a = [1, 2]
b = [1, 2]
a == b   # True — same contents
a is b   # False — different objects in memory
```

Use `==` to compare values, `is` only to compare with `None`, `True`, `False`.

---

## 4. Strings

Strings are **immutable** sequences of Unicode characters.

```python
greeting = "Hello"
name = 'World'
long = """multi
line
string"""
```

**Indexing and slicing:**
```python
s = "Python"
s[0]       # 'P'
s[-1]      # 'n' (last)
s[0:3]     # 'Pyt'  (start:stop, stop exclusive)
s[::2]     # 'Pto'  (every 2nd char)
s[::-1]    # 'nohtyP' (reversed)
```

**Useful methods (there are ~40 — memorize these 12):**
```python
"hello".upper()            # 'HELLO'
"HELLO".lower()            # 'hello'
"  hi  ".strip()           # 'hi'
"a,b,c".split(",")         # ['a', 'b', 'c']
",".join(["a", "b"])       # 'a,b'
"hello".replace("l", "L")  # 'heLLo'
"hello".startswith("he")   # True
"hello".endswith("lo")     # True
"hello".find("ll")         # 2  (-1 if not found)
"42".isdigit()             # True
len("hello")               # 5
"hi" * 3                   # 'hihihi'
```

**f-strings (the modern way to format):**
```python
name = "Ada"
age = 36
print(f"{name} is {age} years old.")
print(f"Pi is approximately {3.14159:.2f}")   # 2 decimal places
print(f"{name!r} uppercase = {name.upper()}") # repr + expression
```

**Real-world use:**
- Parsing log lines (`split`, `strip`)
- Building SQL queries or URLs (f-strings — *never* with user input though, that is SQL injection)
- Cleaning scraped data (`strip`, `replace`, `lower`)

---

## 5. Lists, tuples, sets, dictionaries

### 5.1 Lists — ordered, mutable, allow duplicates

```python
fruits = ["apple", "banana", "cherry"]
fruits[0]                 # 'apple'
fruits.append("date")     # add at end
fruits.insert(0, "kiwi")  # insert at index
fruits.remove("banana")   # remove first occurrence
fruits.pop()              # remove and return last
fruits.sort()             # in place
sorted(fruits)            # returns a new list
len(fruits)               # count
"apple" in fruits         # membership test
```

### 5.2 Tuples — ordered, immutable

```python
point = (3, 4)
x, y = point              # unpacking
coords = (1, 2, 3, 4)
coords[0]                 # 1
# coords[0] = 9   # TypeError — tuples cannot be changed
```

Use tuples when the data has a **fixed shape** (a coordinate, an RGB color, a DB row).

### 5.3 Sets — unordered, unique, mutable

```python
unique_ids = {1, 2, 3, 2, 1}  # {1, 2, 3}
unique_ids.add(4)
unique_ids.discard(2)
{1, 2, 3} & {2, 3, 4}     # {2, 3} intersection
{1, 2, 3} | {3, 4}        # {1, 2, 3, 4} union
{1, 2, 3} - {2}           # {1, 3} difference
```

**Real-world use:** deduplication (`set(my_list)`), fast membership tests.

### 5.4 Dictionaries — key → value mapping, ordered (since Python 3.7)

```python
user = {"name": "Ada", "age": 36, "is_admin": True}
user["name"]              # 'Ada'
user.get("email", "n/a")  # safe access with default
user["email"] = "a@b.com" # add
del user["age"]           # delete
"name" in user            # True
for key, value in user.items():
    print(key, value)
```

**When to use which:**

| Need | Use |
|------|-----|
| Ordered items, changeable | `list` |
| Fixed-shape record | `tuple` |
| Unique values, fast lookup | `set` |
| Key → value lookup | `dict` |

---

## 6. Control flow

### `if` / `elif` / `else`

```python
age = int(input("Age: "))
if age < 13:
    category = "child"
elif age < 20:
    category = "teen"
elif age < 65:
    category = "adult"
else:
    category = "senior"
print(f"Category: {category}")
```

**Truthiness.** These values are **falsy**: `False`, `0`, `0.0`, `""`, `[]`, `{}`, `()`, `None`.
Everything else is truthy.

```python
if my_list:        # idiomatic — "if the list is non-empty"
    process(my_list)
```

### `match` (Python 3.10+)

```python
def http_error(status):
    match status:
        case 400: return "Bad Request"
        case 401 | 403: return "Auth error"
        case 404: return "Not Found"
        case _:   return "Unknown"
```

---

## 7. Loops

### `for` loops — iterate over a sequence

```python
for fruit in ["apple", "banana", "cherry"]:
    print(fruit)

for i in range(5):         # 0, 1, 2, 3, 4
    print(i)

for i, fruit in enumerate(fruits):
    print(i, fruit)

for a, b in zip([1, 2, 3], ["a", "b", "c"]):
    print(a, b)
```

### `while` loops — until a condition is false

```python
password = ""
while password != "secret":
    password = input("Password: ")
```

### `break` / `continue` / `else` on loops

```python
for n in range(2, 10):
    for x in range(2, n):
        if n % x == 0:
            print(f"{n} = {x} * {n//x}")
            break
    else:
        # runs only if the for loop did NOT break
        print(f"{n} is prime")
```

---

## 8. Functions

Functions are reusable blocks of code. Follow **DRY** — Don't Repeat Yourself.

```python
def greet(name, greeting="Hello"):
    """Return a greeting string."""
    return f"{greeting}, {name}!"

greet("Ada")                        # 'Hello, Ada!'
greet("Ada", greeting="Hi")         # 'Hi, Ada!'
```

**Parameter types:**
```python
def f(a, b, *args, **kwargs):
    print(a, b, args, kwargs)

f(1, 2, 3, 4, x=10, y=20)
# 1 2 (3, 4) {'x': 10, 'y': 20}
```

- `*args` packs extra positional args into a tuple.
- `**kwargs` packs extra keyword args into a dict.

**Scope rules (LEGB):** Local → Enclosing → Global → Built-in.

```python
x = 10                       # global
def outer():
    x = 20                   # enclosing
    def inner():
        x = 30               # local
        print(x)             # 30
    inner()
    print(x)                 # 20
outer()
print(x)                     # 10
```

**Lambda (anonymous functions):**
```python
double = lambda n: n * 2
sorted(["apple", "fig", "banana"], key=lambda s: len(s))
# ['fig', 'apple', 'banana']
```

Use `def` for anything more than one expression — lambdas should be short.

---

## 9. Basic file handling

Always use `with` — it closes the file even if an exception is raised.

```python
# Write
with open("notes.txt", "w", encoding="utf-8") as f:
    f.write("line 1\n")
    f.write("line 2\n")

# Read whole file
with open("notes.txt", "r", encoding="utf-8") as f:
    content = f.read()

# Read line by line (memory-efficient)
with open("notes.txt", "r", encoding="utf-8") as f:
    for line in f:
        print(line.rstrip())

# Append
with open("notes.txt", "a", encoding="utf-8") as f:
    f.write("line 3\n")
```

**Modes:** `"r"` read, `"w"` write (overwrites!), `"a"` append, `"rb"/"wb"` binary, `"r+"` read+write.

**Real-world use:** configuration files, logs, simple data stores, CSV/JSON processing.

---

## 10. Basic error handling

```python
try:
    age = int(input("Age: "))
    result = 100 / age
except ValueError:
    print("Not a number.")
except ZeroDivisionError:
    print("Age cannot be zero.")
except Exception as e:
    print(f"Something else went wrong: {e}")
else:
    print(f"Result: {result}")   # runs if no exception
finally:
    print("Done.")                # always runs
```

Rules:
- **Catch specific exceptions**, not bare `except:`.
- Never silence errors with `except: pass` — log at least.
- Raise with `raise ValueError("message")`.

---

## Exercises (beginner)

### Easy
1. Print `"Hello, World!"`.
2. Ask the user their name and print a greeting.
3. Convert Celsius to Fahrenheit.
4. Given a list of numbers, print the largest without using `max()`.
5. Count vowels in a string.
6. Reverse a string without using slicing.
7. Check if a string is a palindrome.
8. FizzBuzz (1–100: print "Fizz" for multiples of 3, "Buzz" for 5, "FizzBuzz" for both).
9. Sum all numbers in a list.
10. Print the multiplication table of `n`.

### Medium
11. Given a sentence, count the frequency of each word (return a dict).
12. Remove duplicates from a list preserving order.
13. Find the second-largest number in a list.
14. Given two lists, return their intersection as a sorted list.
15. Write a function that takes a nested list and returns it flattened (1 level).
16. Simulate rolling two dice 1000 times and print the frequency of each sum.
17. Caesar cipher — shift every letter by `n` positions.
18. Check if two strings are anagrams.
19. Given a list of students and grades as a dict, print the average per student.
20. Read a text file and print the 10 most common words.

### Hard
21. Number guessing game: computer picks 1–100, user guesses, program says higher/lower.
22. Simple bank CLI — deposit, withdraw, balance; store state in a dict; prevent overdraft.
23. Sort a list of dicts (users) by age, then name.
24. Write a function `is_prime(n)` and print primes up to 1000.
25. Caesar cipher + brute-force cracker (try all 25 shifts, print results).

---

## Mini-projects

### Project 1 — CLI Calculator
**Difficulty:** Easy | **Time:** 3–4 hours
**Features:**
- `+`, `-`, `*`, `/`, `**`, `%`
- Handles invalid input gracefully (try/except)
- Loops until the user types `quit`

**Tools:** only built-in Python.
**Expected outcome:** You understand input, loops, conditionals, error handling, and functions.

---

### Project 2 — Command-Line To-Do List
**Difficulty:** Easy–Medium | **Time:** 6–8 hours
**Features:**
- Add / list / complete / delete tasks
- Persist tasks to `tasks.json` between runs
- Show tasks with status, date added, priority

**Tools:** `json` (standard library), `datetime`.
**Expected outcome:** You can model real data with dicts/lists and persist state to disk.

---

### Project 3 — Number Guessing Game (with leaderboard)
**Difficulty:** Medium | **Time:** 4–6 hours
**Features:**
- Computer picks a random number in a range the user chooses
- Tracks number of attempts
- Saves a leaderboard to `scores.json`
- Difficulty levels (easy 1–10, hard 1–1000)

**Tools:** `random`, `json`.
**Expected outcome:** You combine randomness, loops, file I/O, and data modeling.

---

## Common beginner mistakes

| Mistake | Fix |
|---------|-----|
| `if x = 5:` — using `=` instead of `==` | `==` compares; `=` assigns |
| Forgetting the `:` at the end of `if`/`for`/`def` | Python uses colons + indentation |
| Inconsistent indentation (tabs vs spaces) | Configure editor to use **4 spaces** |
| `input()` returns a string — not an int | Wrap with `int(...)` if you need a number |
| Modifying a list while iterating it | Iterate over a copy: `for x in my_list[:]` |
| Mutable default arguments: `def f(x=[]):` | Use `def f(x=None):` then `if x is None: x = []` |
| Using `==` with `None` | Use `is None` and `is not None` |
| Catching bare `except:` | Catch specific exceptions; log the error |
| Not using `with` for files | Always use `with open(...) as f:` |
| Copy-pasting code | Turn it into a function |

---

## Practice platforms

- **Exercism** (<https://exercism.org/tracks/python>) — free, mentored.
- **HackerRank Python track** — structured, 115+ problems.
- **LeetCode Easy** — start with string/array problems.
- **Codewars** — gamified, great community.
- **PyBites** — short, realistic challenges.

Do at least **20 exercises per week** during this phase.

---

## Resources

**Free:**
- **Official Python tutorial:** <https://docs.python.org/3/tutorial/> (read cover to cover)
- **Automate the Boring Stuff with Python** by Al Sweigart — free online
- **Real Python** basics track — <https://realpython.com/start-here/>
- **CS50's Introduction to Python** (Harvard, free on edX)

**Books:**
- *Python Crash Course* — Eric Matthes (excellent beginner book)
- *Automate the Boring Stuff* — Al Sweigart

**Tools:**
- **VS Code** + Python extension
- **Python Tutor** (<https://pythontutor.com/>) — visualize code step by step
- **Replit** — online Python in your browser

---

## Phase 1 checklist

By the end of Phase 1 you must be able to tick every box below.

**Knowledge**
- [ ] I can explain what a variable is and list Python's primitive types.
- [ ] I know the difference between `==` and `is`.
- [ ] I can slice strings and lists with `[start:stop:step]`.
- [ ] I can choose between list / tuple / set / dict for a given problem.
- [ ] I know what truthy and falsy values are.
- [ ] I understand function scope (LEGB).
- [ ] I can explain what `*args` and `**kwargs` do.
- [ ] I understand why mutable default arguments are dangerous.

**Skills**
- [ ] I can read input from the user and convert it.
- [ ] I can write a function that takes multiple arguments and returns a value.
- [ ] I can read and write text files using `with open(...)`.
- [ ] I can catch a specific exception and handle it gracefully.
- [ ] I can debug a program using `print()` and read tracebacks.
- [ ] I can run a `.py` file from the command line.

**Portfolio**
- [ ] CLI calculator built and on GitHub.
- [ ] To-Do list CLI built with JSON persistence.
- [ ] Number-guessing game with leaderboard.
- [ ] At least 30 exercises completed on Exercism / LeetCode.

➡ When all boxes are ticked, open [`02_phase_intermediate.md`](02_phase_intermediate.md).
