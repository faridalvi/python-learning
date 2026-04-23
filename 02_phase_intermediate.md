# Phase 2 — Intermediate (Weeks 7–12)

> **Goal:** Write clean, modular, object-oriented Python. Use the standard library fluently. Ship real tools.

**Duration:** ~6 weeks | **Time budget:** ~100 hours total (~17 h/week) | **Prerequisite:** Phase 1 complete

---

## Table of contents

1. [Object-Oriented Programming](#1-object-oriented-programming)
2. [Inheritance and polymorphism](#2-inheritance-and-polymorphism)
3. [Special (dunder) methods](#3-special-dunder-methods)
4. [Advanced error handling](#4-advanced-error-handling)
5. [Modules and packages](#5-modules-and-packages)
6. [Virtual environments and pip](#6-virtual-environments-and-pip)
7. [Working with data formats (JSON, CSV, Pickle)](#7-working-with-data-formats)
8. [`collections`, `itertools`, `functools`](#8-collections-itertools-functools)
9. [Regular expressions](#9-regular-expressions)
10. [`datetime`, `pathlib`, `os`, `argparse`](#10-datetime-pathlib-os-argparse)
11. [Testing with `pytest`](#11-testing-with-pytest)
12. [Git & GitHub fundamentals](#12-git--github-fundamentals)
13. [Exercises](#exercises-intermediate)
14. [Mini-projects](#mini-projects)
15. [Common mistakes](#common-intermediate-mistakes)
16. [Phase 2 checklist](#phase-2-checklist)

---

## 1. Object-Oriented Programming

**Why OOP?** To bundle *data* and the *behavior that operates on that data* together. This scales better than passing large dicts around.

### Defining a class

```python
class BankAccount:
    """A simple bank account."""

    bank_name = "PyBank"   # class attribute (shared by all instances)

    def __init__(self, owner: str, balance: float = 0.0):
        self.owner = owner           # instance attribute
        self.balance = balance

    def deposit(self, amount: float) -> None:
        if amount <= 0:
            raise ValueError("Amount must be positive")
        self.balance += amount

    def withdraw(self, amount: float) -> None:
        if amount > self.balance:
            raise ValueError("Insufficient funds")
        self.balance -= amount

    def __str__(self) -> str:
        return f"{self.owner}: ${self.balance:.2f}"


acc = BankAccount("Ada", 100)
acc.deposit(50)
acc.withdraw(30)
print(acc)                    # Ada: $120.00
print(BankAccount.bank_name)  # PyBank
```

**Key terms:**
- **Class**: the blueprint.
- **Instance**: a specific object created from the class.
- **`self`**: the instance being worked on (always the first parameter of instance methods).
- **`__init__`**: the constructor — runs when you call `BankAccount(...)`.

### Class vs instance attributes
```python
class Dog:
    species = "Canis familiaris"   # class attribute
    def __init__(self, name):
        self.name = name           # instance attribute
```

### `@classmethod` and `@staticmethod`
```python
class Date:
    def __init__(self, year, month, day):
        self.year, self.month, self.day = year, month, day

    @classmethod
    def from_string(cls, s: str):
        y, m, d = map(int, s.split("-"))
        return cls(y, m, d)

    @staticmethod
    def is_valid(y, m, d) -> bool:
        return 1 <= m <= 12 and 1 <= d <= 31

d = Date.from_string("2026-01-15")
Date.is_valid(2026, 1, 15)   # True
```

- `@classmethod` — receives the class as `cls` (used for alternate constructors).
- `@staticmethod` — receives nothing; just a function grouped with the class.

### `@property` — computed attributes
```python
class Circle:
    def __init__(self, radius: float):
        self.radius = radius

    @property
    def area(self) -> float:
        return 3.14159 * self.radius ** 2

c = Circle(5)
c.area          # 78.53975 — accessed like an attribute, not a method
```

Use `@property` when a value *feels* like an attribute but needs computation.

---

## 2. Inheritance and polymorphism

```python
class Animal:
    def __init__(self, name: str):
        self.name = name
    def speak(self) -> str:
        return "..."

class Dog(Animal):
    def speak(self) -> str:
        return "Woof"

class Cat(Animal):
    def speak(self) -> str:
        return "Meow"

for pet in [Dog("Rex"), Cat("Mia")]:
    print(pet.name, pet.speak())
```

**`super()`** — call the parent's method:
```python
class Puppy(Dog):
    def __init__(self, name, age):
        super().__init__(name)    # call Dog.__init__
        self.age = age
```

**Multiple inheritance + MRO (Method Resolution Order):**
```python
class A: pass
class B(A): pass
class C(A): pass
class D(B, C): pass

D.__mro__
# (D, B, C, A, object)
```
Python uses the **C3 linearization** algorithm — avoid deep MI trees, use **mixins** for cross-cutting concerns (e.g., a `LoggingMixin`).

---

## 3. Special (dunder) methods

Dunder = "double underscore". These customize how objects behave with built-in operations.

```python
class Vector:
    def __init__(self, x, y):
        self.x, self.y = x, y

    def __repr__(self):                       # unambiguous, for developers
        return f"Vector({self.x}, {self.y})"

    def __str__(self):                        # readable, for users
        return f"({self.x}, {self.y})"

    def __add__(self, other):                 # v1 + v2
        return Vector(self.x + other.x, self.y + other.y)

    def __eq__(self, other):                  # v1 == v2
        return (self.x, self.y) == (other.x, other.y)

    def __len__(self):                        # len(v)
        return int((self.x**2 + self.y**2) ** 0.5)

    def __iter__(self):                       # for coord in v:
        yield self.x
        yield self.y
```

**Commonly used dunders:**

| Method | Triggered by |
|--------|--------------|
| `__init__` | `Cls(...)` |
| `__repr__` | `repr(obj)` or REPL display |
| `__str__` | `str(obj)`, `print(obj)` |
| `__eq__` | `==` |
| `__lt__`, `__le__`, etc. | `<`, `<=`, … |
| `__hash__` | `hash(obj)`, set/dict key |
| `__len__` | `len(obj)` |
| `__iter__`, `__next__` | `for x in obj:` |
| `__getitem__`, `__setitem__` | `obj[key]` |
| `__call__` | `obj()` |
| `__enter__`, `__exit__` | `with obj:` |

### `@dataclass` — removes the boilerplate

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: float
    y: float

p = Point(1, 2)
print(p)          # Point(x=1, y=2)
p == Point(1, 2)  # True — __eq__ auto-generated
```

Use `@dataclass` for 90% of simple "bag of data" classes. Use regular classes when you need rich behavior.

---

## 4. Advanced error handling

### Exception hierarchy
```
BaseException
 └── Exception
      ├── ArithmeticError  (ZeroDivisionError, OverflowError)
      ├── LookupError      (IndexError, KeyError)
      ├── OSError          (FileNotFoundError, PermissionError)
      ├── ValueError
      ├── TypeError
      └── RuntimeError
```

**Catch specific exceptions first, generic last:**
```python
try:
    config = json.loads(open("config.json").read())
except FileNotFoundError:
    config = DEFAULT_CONFIG
except json.JSONDecodeError as e:
    raise ValueError(f"Malformed config: {e}") from e
```

### Custom exceptions
```python
class InsufficientFundsError(Exception):
    def __init__(self, balance, amount):
        super().__init__(f"Tried to withdraw {amount} with balance {balance}")
        self.balance = balance
        self.amount = amount
```

Define custom exceptions whenever callers might want to catch a *specific* failure mode.

### `try` / `except` / `else` / `finally`

```python
try:
    f = open("data.txt")
except FileNotFoundError:
    print("Missing file")
else:
    data = f.read()     # runs only if no exception
finally:
    f.close() if 'f' in dir() else None   # always runs
```

### Exception chaining: `raise ... from ...`
```python
try:
    int("abc")
except ValueError as e:
    raise RuntimeError("Config corrupted") from e
```
The traceback will show **both** causes — invaluable for debugging.

---

## 5. Modules and packages

A **module** is a `.py` file. A **package** is a directory containing `__init__.py` (optional in Python 3.3+ but still common).

```
myapp/
├── __init__.py
├── main.py
├── utils.py
└── data/
    ├── __init__.py
    └── loader.py
```

**Imports:**
```python
# Absolute imports (preferred)
from myapp.data.loader import load_csv
from myapp import utils

# Relative imports (inside the package only)
from .loader import load_csv         # same package
from ..utils import helper           # parent package
```

### `if __name__ == "__main__":` idiom
```python
# utils.py
def double(x): return x * 2

def _test():
    assert double(3) == 6

if __name__ == "__main__":
    _test()
```
This block runs only when the file is executed directly (`python utils.py`), not when imported.

---

## 6. Virtual environments and pip

**Never install packages globally.** Every project gets its own sandbox.

```bash
# Create
python -m venv .venv

# Activate
# Linux / macOS:
source .venv/bin/activate
# Windows (PowerShell):
.venv\Scripts\Activate.ps1

# Install
pip install requests pandas

# Save dependencies
pip freeze > requirements.txt

# On a new machine
pip install -r requirements.txt
```

**Modern alternative:** [`uv`](https://github.com/astral-sh/uv) (blazing fast, written in Rust) or [`poetry`](https://python-poetry.org/) (dependency resolver + packaging).

Add `.venv/` to your `.gitignore`.

---

## 7. Working with data formats

### JSON
```python
import json

data = {"name": "Ada", "languages": ["Python", "Go"]}

# Serialize
with open("user.json", "w") as f:
    json.dump(data, f, indent=2)

# Deserialize
with open("user.json") as f:
    loaded = json.load(f)

# Strings instead of files
s = json.dumps(data)
d = json.loads(s)
```

### CSV
```python
import csv

# Read
with open("users.csv", newline="") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row["name"], row["email"])

# Write
with open("out.csv", "w", newline="") as f:
    writer = csv.DictWriter(f, fieldnames=["name", "age"])
    writer.writeheader()
    writer.writerow({"name": "Ada", "age": 36})
```

### Pickle (Python-only binary)
```python
import pickle

with open("model.pkl", "wb") as f:
    pickle.dump(obj, f)

with open("model.pkl", "rb") as f:
    obj = pickle.load(f)
```
**Never unpickle untrusted data** — it can execute arbitrary code.

---

## 8. `collections`, `itertools`, `functools`

### `collections`

```python
from collections import Counter, defaultdict, deque, namedtuple

# Counter — frequency counting
Counter("mississippi").most_common(2)   # [('i', 4), ('s', 4)]

# defaultdict — no KeyError on missing keys
word_lengths = defaultdict(list)
for word in ["apple", "pear", "fig"]:
    word_lengths[len(word)].append(word)

# deque — O(1) appends/pops from both ends
q = deque([1, 2, 3])
q.appendleft(0)
q.pop()

# namedtuple — tuple with named fields
Point = namedtuple("Point", "x y")
p = Point(1, 2)
p.x   # 1
```

### `itertools`

```python
from itertools import chain, combinations, permutations, groupby, islice

list(chain([1, 2], [3, 4]))                    # [1, 2, 3, 4]
list(combinations([1, 2, 3], 2))               # [(1,2), (1,3), (2,3)]
list(permutations([1, 2, 3], 2))               # 6 arrangements
list(islice(range(100), 5, 10))                # [5, 6, 7, 8, 9]
```

### `functools`

```python
from functools import reduce, lru_cache, partial

reduce(lambda a, b: a + b, [1, 2, 3, 4])      # 10

@lru_cache(maxsize=128)
def fib(n):
    return n if n < 2 else fib(n-1) + fib(n-2)

add = lambda a, b: a + b
add5 = partial(add, 5)
add5(10)   # 15
```

---

## 9. Regular expressions

```python
import re

pattern = r"\b(\w+)@(\w+\.\w+)\b"
text = "email me at ada@example.com or bob@x.io"

# Find all matches
re.findall(pattern, text)
# [('ada', 'example.com'), ('bob', 'x.io')]

# Replace
re.sub(r"\d+", "N", "year 2026 Q2")            # 'year N QN'

# Compile for re-use
email_re = re.compile(r"^[\w.+-]+@[\w-]+\.[\w.-]+$")
email_re.match("a@b.com")                      # <Match> or None
```

**Common tokens:** `\d` digit, `\w` word char, `\s` whitespace, `+` 1+, `*` 0+, `?` 0 or 1, `{n,m}` range, `^` start, `$` end, `[abc]` set, `(...)` group.

---

## 10. `datetime`, `pathlib`, `os`, `argparse`

### `datetime`
```python
from datetime import datetime, timedelta, timezone

now = datetime.now(timezone.utc)
later = now + timedelta(days=7, hours=3)
now.isoformat()                              # '2026-04-23T...'
datetime.fromisoformat("2026-04-23T10:00:00+00:00")
now.strftime("%Y-%m-%d %H:%M")
```

### `pathlib` — the modern way to handle paths
```python
from pathlib import Path

p = Path("data") / "users.csv"
p.exists()
p.is_file()
p.parent                 # Path('data')
p.stem                   # 'users'
p.suffix                 # '.csv'
p.read_text()            # read content
p.write_text("hi")
for f in Path(".").glob("*.py"):
    print(f)
```

Prefer `pathlib.Path` over the older `os.path`.

### `argparse` — build real CLIs
```python
import argparse

parser = argparse.ArgumentParser(description="Resize an image.")
parser.add_argument("input")
parser.add_argument("-o", "--output", default="out.png")
parser.add_argument("--scale", type=float, default=0.5)
parser.add_argument("-v", "--verbose", action="store_true")
args = parser.parse_args()

print(args.input, args.scale, args.verbose)
```

---

## 11. Testing with `pytest`

Install: `pip install pytest`.

```python
# src/math_utils.py
def add(a, b): return a + b
def divide(a, b):
    if b == 0: raise ValueError("Cannot divide by zero")
    return a / b
```

```python
# tests/test_math_utils.py
import pytest
from src.math_utils import add, divide

def test_add():
    assert add(2, 3) == 5

@pytest.mark.parametrize("a, b, expected", [
    (1, 1, 1.0),
    (10, 2, 5.0),
    (-4, 2, -2.0),
])
def test_divide_cases(a, b, expected):
    assert divide(a, b) == expected

def test_divide_by_zero_raises():
    with pytest.raises(ValueError, match="divide by zero"):
        divide(1, 0)
```

Run:
```bash
pytest -v
pytest --cov=src   # with pytest-cov
```

**Testing rules:**
1. One test = one behavior.
2. Name tests clearly: `test_<unit>_<condition>_<expected>`.
3. Tests are **first-class code**. Refactor them too.
4. Aim for 70–80% coverage — don't chase 100%.

---

## 12. Git & GitHub fundamentals

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin git@github.com:you/project.git
git push -u origin main

# Daily workflow
git checkout -b feat/new-thing
# ... edit code ...
git add -p                    # review changes chunk by chunk
git commit -m "Add X"
git push -u origin feat/new-thing
# open a Pull Request on GitHub
```

**Write good commit messages:**
```
short imperative summary (< 50 chars)

Optional body paragraph explaining *why*, not what.
```

---

## Exercises (intermediate)

### Easy
1. Create a `Book` class with `title`, `author`, `year`. Add `__repr__`.
2. Create a `Rectangle` class with `area` and `perimeter` as `@property`.
3. Given `@dataclass`, refactor your old `Book` class.
4. Parse a CSV of users and print emails whose domain ends with `.edu`.
5. Read a JSON config file and override it with command-line args.

### Medium
6. Build an `Animal` → `Dog`/`Cat`/`Bird` hierarchy with polymorphic `speak()`.
7. Write a `Stack` and `Queue` class with tests.
8. Using `collections.Counter`, print the 5 most common words in a file.
9. Regex: extract all URLs from a block of text.
10. Write a `Timer` context manager that prints the elapsed time.
11. Using `argparse`, build a CLI that converts between Celsius/Fahrenheit/Kelvin.
12. Write `pytest` tests with at least 3 parametrized cases.

### Hard
13. Implement a `LinkedList` class with `append`, `prepend`, `remove`, `__iter__`.
14. Build a small event system: `Emitter.on('event', callback)`, `.emit('event', data)`.
15. Parse an INI file into a nested dict without using `configparser`.
16. Implement `shutil.copytree` using `pathlib`.
17. Write a decorator-free retry function (takes a callable, retries N times with backoff).
18. Build a currency converter that reads rates from a JSON file and validates input.

---

## Mini-projects

### Project 4 — Weather CLI
**Difficulty:** Medium | **Time:** 8–10 hours
**Features:**
- Fetch current weather from OpenWeatherMap / wttr.in
- Cache responses on disk (TTL 10 minutes)
- Nicely formatted output, colors (use `rich`)
- `--units metric|imperial`, `--json` for scriptable output

**Tools:** `requests`, `argparse`, `pathlib`, `json`, `rich`.
**Expected outcome:** You can call HTTP APIs, cache results, and build polished CLIs.

---

### Project 5 — CSV Report Generator
**Difficulty:** Medium | **Time:** 10–12 hours
**Features:**
- Read a CSV of sales (product, price, quantity, date, region)
- Compute total revenue per region, top 10 products, monthly trend
- Output a formatted text report + optional JSON
- Full pytest suite (at least 10 tests)

**Tools:** `csv`, `collections`, `datetime`, `argparse`, `pytest`.
**Expected outcome:** Realistic ETL on structured data with proper testing.

---

### Project 6 — Markdown → HTML converter
**Difficulty:** Medium–Hard | **Time:** 12–15 hours
**Features:**
- Parse a Markdown file (headings, bold, italic, links, lists, code blocks)
- Output valid HTML
- Watch mode (`-w`): re-converts on file save
- Tested with `pytest` for every syntax rule

**Tools:** `re`, `pathlib`, `watchdog` (optional), `pytest`.
**Expected outcome:** You build a real parser with regex, OOP, and good tests.

---

## Common intermediate mistakes

| Mistake | Fix |
|---------|-----|
| Putting business logic in `__init__` | Keep constructors light; use class methods for complex creation |
| Forgetting `self` in method definitions | Every instance method's first param is `self` |
| Overusing inheritance for code reuse | Prefer composition (has-a) over inheritance (is-a) |
| Catching exceptions just to `print` and `pass` | Either handle it meaningfully or let it propagate |
| Installing packages globally | Always use a `venv` |
| Committing `.venv/`, `__pycache__/`, `.DS_Store` to git | Use a proper `.gitignore` |
| Writing tests after the fact — then never | Write tests *alongside* the code |
| Using `print` for logs in a real app | Use the `logging` module |
| Comparing strings with regex when `in` / `startswith` works | Don't reach for regex unless you need it |
| Using mutable class attributes by accident | Initialize inside `__init__`, not at class level |

---

## Practice platforms

- **LeetCode Medium** — string + hashmap problems.
- **Codewars 5–4 kyu** — realistic puzzles.
- **pytest on real code** — write tests for a small open-source package.
- **Advent of Code** past years — puzzle-driven, forces intermediate skills.

---

## Resources

**Free:**
- **Real Python Intermediate** — OOP, decorators, packaging
- **Python docs — Standard Library** — browse `collections`, `itertools`, `functools`
- **Fluent Python** slides / talks by Luciano Ramalho

**Books:**
- *Fluent Python* (2nd ed.) — Luciano Ramalho *(start Chapters 1–9)*
- *Effective Python* — Brett Slatkin (90 high-leverage tips)

**Videos:**
- Corey Schafer's Python OOP series on YouTube (free, excellent)
- Arjan Codes — design-pattern-in-Python channel

---

## Phase 2 checklist

**Knowledge**
- [ ] I can explain `@classmethod` vs `@staticmethod`.
- [ ] I know when to use `@dataclass` vs a hand-written class.
- [ ] I can describe the MRO and why it matters.
- [ ] I know at least 8 dunder methods and when each is triggered.
- [ ] I can articulate the exception hierarchy.
- [ ] I know what a `venv` is and why.
- [ ] I understand absolute vs relative imports.

**Skills**
- [ ] I can design a small class hierarchy for a real problem.
- [ ] I can read/write JSON and CSV without looking it up.
- [ ] I can write a regex to match emails / URLs / dates.
- [ ] I can build a CLI with `argparse`.
- [ ] I can set up `pytest` and write parametrized tests.
- [ ] I use `git` daily with branches and PRs.

**Portfolio**
- [ ] Weather CLI published on GitHub.
- [ ] CSV Report Generator published with tests + README.
- [ ] Markdown → HTML converter published.
- [ ] At least one `pytest` suite with > 70% coverage.

➡ When all boxes are ticked, open [`03_phase_advanced.md`](03_phase_advanced.md).
