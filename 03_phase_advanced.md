# Phase 3 — Advanced (Weeks 13–18)

> **Goal:** Write idiomatic, performant, concurrent Python. Understand what happens *under the hood*. Build and ship production-grade services.

**Duration:** ~6 weeks | **Time budget:** ~120 hours (~20 h/week) | **Prerequisite:** Phase 2 complete

---

## Table of contents

1. [Iterators and iteration protocol](#1-iterators-and-iteration-protocol)
2. [Generators and `yield`](#2-generators-and-yield)
3. [Decorators](#3-decorators)
4. [Context managers](#4-context-managers)
5. [Type hints and static typing](#5-type-hints-and-static-typing)
6. [Concurrency: threads, processes, GIL](#6-concurrency-threads-processes-gil)
7. [Async / await](#7-async--await)
8. [Networking and HTTP](#8-networking-and-http)
9. [Databases and SQLAlchemy](#9-databases-and-sqlalchemy)
10. [Logging — the right way](#10-logging--the-right-way)
11. [Profiling and performance](#11-profiling-and-performance)
12. [Advanced testing](#12-advanced-testing)
13. [Exercises](#exercises-advanced)
14. [Mini-projects](#mini-projects)
15. [Common mistakes](#common-advanced-mistakes)
16. [Phase 3 checklist](#phase-3-checklist)

---

## 1. Iterators and iteration protocol

An **iterable** is anything you can loop over. An **iterator** is an object with `__next__` that produces values one at a time.

```python
nums = [1, 2, 3]           # iterable
it = iter(nums)            # iterator
next(it)                   # 1
next(it)                   # 2
next(it)                   # 3
next(it)                   # StopIteration
```

Under the hood, `for x in nums:` calls `iter(nums)` once then `next(it)` repeatedly until `StopIteration`.

### Writing your own iterator
```python
class CountDown:
    def __init__(self, start): self.n = start
    def __iter__(self): return self
    def __next__(self):
        if self.n <= 0: raise StopIteration
        v = self.n
        self.n -= 1
        return v

for x in CountDown(3):
    print(x)     # 3, 2, 1
```

**Real use:** streaming large files line by line, paginated APIs, infinite sequences.

---

## 2. Generators and `yield`

Generators are iterators written as functions. **Lazy** — they produce values on demand.

```python
def count_down(n):
    while n > 0:
        yield n
        n -= 1

for x in count_down(3): print(x)     # 3, 2, 1
```

Each `yield` pauses the function, returning a value. Next call resumes after `yield`.

### Why generators matter — memory

```python
# BAD: loads entire file into memory
def read_lines(path):
    with open(path) as f:
        return f.readlines()

# GOOD: yields one line at a time — works on a 100 GB file
def read_lines(path):
    with open(path) as f:
        for line in f:
            yield line.rstrip()
```

### Generator expressions
```python
squares = (x*x for x in range(10))        # generator, not a list
sum(x*x for x in range(1_000_000))        # memory-efficient
```

### Pipelining generators — elegant data processing
```python
def read_rows(path):
    with open(path) as f:
        for line in f:
            yield line.strip().split(",")

def to_dict(rows, headers):
    for row in rows:
        yield dict(zip(headers, row))

def filter_active(users):
    for u in users:
        if u["status"] == "active":
            yield u

rows = read_rows("users.csv")
headers = next(rows)
active = filter_active(to_dict(rows, headers))
for u in active:
    print(u["email"])
```

Each stage processes one record at a time — O(1) memory.

---

## 3. Decorators

A decorator is a **function that takes a function and returns a new function**.

```python
import functools, time

def timed(func):
    @functools.wraps(func)          # preserves name and docstring
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        print(f"{func.__name__} took {time.perf_counter() - start:.3f}s")
        return result
    return wrapper

@timed
def slow_add(a, b):
    time.sleep(0.5)
    return a + b

slow_add(2, 3)   # slow_add took 0.501s → 5
```

### Decorators with arguments
```python
def retry(times: int):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(times):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == times - 1: raise
        return wrapper
    return decorator

@retry(times=3)
def fetch_url(url): ...
```

### Class decorators
```python
def singleton(cls):
    instances = {}
    def get(*args, **kwargs):
        if cls not in instances:
            instances[cls] = cls(*args, **kwargs)
        return instances[cls]
    return get

@singleton
class Config: ...
```

**Real-world decorators you'll meet:**
- `@staticmethod`, `@classmethod`, `@property`
- `@functools.lru_cache` — memoization
- `@dataclass`
- Flask: `@app.route("/")`
- Pytest: `@pytest.fixture`, `@pytest.mark.parametrize`

---

## 4. Context managers

Anything used with `with` is a context manager. They guarantee setup + cleanup, even on exception.

```python
with open("f.txt") as f:            # opens + closes automatically
    data = f.read()
```

### Build one as a class
```python
class DBConnection:
    def __enter__(self):
        self.conn = connect(...)
        return self.conn
    def __exit__(self, exc_type, exc_val, tb):
        self.conn.close()
        return False           # re-raise exceptions
```

### Build one as a generator with `@contextmanager`
```python
from contextlib import contextmanager
import time

@contextmanager
def timer(label):
    start = time.perf_counter()
    yield
    elapsed = time.perf_counter() - start
    print(f"{label}: {elapsed:.3f}s")

with timer("query"):
    rows = db.query("SELECT ...")
```

### Multiple context managers
```python
with open("a") as fa, open("b", "w") as fb:
    fb.write(fa.read())
```

### `contextlib.ExitStack` — dynamic stack
```python
from contextlib import ExitStack
with ExitStack() as stack:
    files = [stack.enter_context(open(p)) for p in paths]
    # all files closed on exit
```

---

## 5. Type hints and static typing

Type hints are **documentation the computer can check**. Python does not enforce them at runtime, but tools like `mypy` catch bugs before you ship.

```python
from typing import Optional

def greet(name: str, loud: bool = False) -> str:
    msg = f"Hello, {name}!"
    return msg.upper() if loud else msg

def find_user(user_id: int) -> Optional[dict]:   # or dict | None (3.10+)
    ...
```

### Common patterns (3.10+ syntax)
```python
def total(nums: list[int]) -> int: ...
def lookup(m: dict[str, int]) -> int | None: ...

from typing import Callable, Iterable, TypeVar, Generic

T = TypeVar("T")
def first(items: Iterable[T]) -> T | None:
    for x in items: return x
    return None

Handler = Callable[[str, dict], bytes]
```

### `@dataclass` + type hints
```python
from dataclasses import dataclass

@dataclass
class User:
    id: int
    name: str
    email: str
    is_admin: bool = False
```

### Pydantic — runtime validation
```python
from pydantic import BaseModel, EmailStr

class User(BaseModel):
    id: int
    email: EmailStr
    age: int | None = None

User(id=1, email="x@y.com")        # validated + coerced
User(id="not-an-int", email="x")   # raises ValidationError
```

Use **dataclasses** for internal objects, **pydantic** for data at system boundaries (HTTP payloads, config files, DB rows).

### Static checking
```bash
pip install mypy
mypy src/
```

---

## 6. Concurrency: threads, processes, GIL

### The GIL (Global Interpreter Lock)
Only **one thread** executes Python bytecode at a time in CPython. Threads still help with **I/O-bound** work (file/network waits release the GIL) but **not CPU-bound** work.

### Rule of thumb
| Workload | Use |
|----------|-----|
| I/O-bound (HTTP, DB, disk) | **`asyncio`** (preferred) or threads |
| CPU-bound (crunching numbers) | **`multiprocessing`** or C libs (NumPy) |
| Mix | Combine: `asyncio` + process pool |

### Threads
```python
from concurrent.futures import ThreadPoolExecutor
import requests

urls = ["https://...", ...]

with ThreadPoolExecutor(max_workers=8) as ex:
    responses = list(ex.map(requests.get, urls))
```

### Processes
```python
from concurrent.futures import ProcessPoolExecutor

def heavy(n): return sum(i*i for i in range(n))

with ProcessPoolExecutor() as ex:
    results = list(ex.map(heavy, [10**7]*8))
```

### Shared state — locks
```python
from threading import Lock
lock = Lock()
counter = 0
def inc():
    global counter
    with lock:
        counter += 1
```

Prefer **message passing** (queues) over shared mutable state.

---

## 7. Async / await

`asyncio` is for **high-concurrency I/O** — thousands of HTTP requests, WebSocket clients, etc. A single thread multiplexes work cooperatively.

```python
import asyncio, aiohttp

async def fetch(session, url):
    async with session.get(url) as r:
        return await r.text()

async def main():
    urls = ["https://example.com"] * 100
    async with aiohttp.ClientSession() as session:
        tasks = [fetch(session, u) for u in urls]
        pages = await asyncio.gather(*tasks)
    print(len(pages))

asyncio.run(main())
```

### Key concepts
- **Coroutine** — function defined with `async def`; returns a coroutine object.
- **`await`** — pause here until the awaited coroutine completes.
- **Task** — a scheduled coroutine (`asyncio.create_task(coro)`).
- **Event loop** — the scheduler; `asyncio.run` creates one.

### Common primitives
```python
await asyncio.sleep(1)                          # non-blocking sleep
await asyncio.gather(t1, t2, t3)                # wait for all
await asyncio.wait_for(task, timeout=5)         # with timeout
async with asyncio.TaskGroup() as tg:           # 3.11+
    tg.create_task(fetch(s, u1))
    tg.create_task(fetch(s, u2))
```

### Don't mix blocking code in async

```python
# BAD — blocks the event loop
await asyncio.gather(*[async_fn() for _ in range(10)])
time.sleep(5)                 # freezes everything

# GOOD
await asyncio.sleep(5)        # async equivalent
await loop.run_in_executor(None, blocking_fn)  # push to thread pool
```

---

## 8. Networking and HTTP

### `requests` (sync) — simple, best for scripts
```python
import requests

r = requests.get("https://api.example.com/users", params={"page": 1}, timeout=5)
r.raise_for_status()
users = r.json()

r = requests.post(url, json={"name": "Ada"}, headers={"Authorization": f"Bearer {token}"})
```

### `httpx` — modern, sync + async in one
```python
import httpx

async with httpx.AsyncClient() as client:
    r = await client.get(url, timeout=5.0)
```

### Low-level sockets (for context)
```python
import socket
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.connect(("example.com", 80))
s.sendall(b"GET / HTTP/1.0\r\nHost: example.com\r\n\r\n")
print(s.recv(4096))
```

You will rarely write sockets by hand in application code — but understanding them helps debug networking issues.

---

## 9. Databases and SQLAlchemy

### SQLite (built in)
```python
import sqlite3

conn = sqlite3.connect("app.db")
conn.execute("CREATE TABLE IF NOT EXISTS users(id INTEGER, name TEXT)")
conn.execute("INSERT INTO users VALUES (?, ?)", (1, "Ada"))
conn.commit()
rows = conn.execute("SELECT * FROM users").fetchall()
conn.close()
```

**Always use parameterized queries** — `?` placeholders — or you open yourself to SQL injection.

### SQLAlchemy 2.0 (modern ORM)
```python
from sqlalchemy import create_engine, String
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, Session

engine = create_engine("sqlite:///app.db", echo=True)

class Base(DeclarativeBase): pass

class User(Base):
    __tablename__ = "users"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(50))
    email: Mapped[str] = mapped_column(String(120), unique=True)

Base.metadata.create_all(engine)

with Session(engine) as session:
    session.add(User(name="Ada", email="ada@x.com"))
    session.commit()

    user = session.query(User).filter_by(email="ada@x.com").first()
```

For production, use **PostgreSQL** and **Alembic** for migrations.

---

## 10. Logging — the right way

Never use `print` for real applications.

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s: %(message)s",
)
log = logging.getLogger(__name__)

log.debug("low-level detail")
log.info("user logged in: %s", user_id)
log.warning("rate limit near for %s", client_ip)
log.error("db write failed: %s", exc_info=True)
log.critical("disk full")
```

### In a library/package
```python
log = logging.getLogger(__name__)   # NEVER call basicConfig in libraries
```
The application chooses the handler; the library just emits.

### Structured logging (production)
Use `structlog` or `logging` with a JSON formatter — logs go to stdout, an aggregator (CloudWatch, Datadog, Loki) indexes them.

---

## 11. Profiling and performance

### Time a small snippet — `timeit`
```python
import timeit
timeit.timeit("sum(range(100))", number=10_000)
```

### Profile a whole program — `cProfile`
```bash
python -m cProfile -s cumulative myapp.py
```

Or in code:
```python
import cProfile, pstats
with cProfile.Profile() as pr:
    expensive()
pstats.Stats(pr).sort_stats("cumulative").print_stats(20)
```

### Line-level — `line_profiler`
```bash
pip install line_profiler
# add @profile decorator, then
kernprof -l -v script.py
```

### Memory — `memory_profiler`, `tracemalloc`
```python
import tracemalloc
tracemalloc.start()
# ... run code ...
snap = tracemalloc.take_snapshot()
for stat in snap.statistics("lineno")[:10]:
    print(stat)
```

### Optimization priorities (in order)
1. **Measure first.** Guessing is worse than useless.
2. **Use the right data structure.** `set` for membership, `dict` for lookups.
3. **Use built-ins / NumPy.** They are C-backed.
4. **Avoid repeated work.** Cache with `functools.lru_cache`.
5. **Parallelize** (threads for I/O, processes for CPU).
6. **Rewrite the hot path in C / Cython / Rust** — last resort.

---

## 12. Advanced testing

### Fixtures — reusable test setup
```python
# conftest.py
import pytest

@pytest.fixture
def tmp_db(tmp_path):
    db = tmp_path / "test.db"
    init_schema(db)
    yield db
    # cleanup runs automatically via tmp_path
```

### Mocking
```python
from unittest.mock import patch, MagicMock

def test_fetch_uses_cache(monkeypatch):
    mock_response = MagicMock(status_code=200, json=lambda: {"ok": True})
    with patch("mymodule.requests.get", return_value=mock_response) as mock_get:
        result = fetch("http://x")
        mock_get.assert_called_once_with("http://x", timeout=5)
        assert result == {"ok": True}
```

### Property-based testing with `hypothesis`
```python
from hypothesis import given, strategies as st

@given(st.lists(st.integers()))
def test_sort_is_idempotent(xs):
    assert sorted(sorted(xs)) == sorted(xs)
```

### Coverage
```bash
pip install pytest-cov
pytest --cov=src --cov-report=term-missing
```

Aim for **70–80%** on business logic. Don't chase 100% — diminishing returns.

---

## Exercises (advanced)

### Easy
1. Write a generator that yields Fibonacci numbers forever.
2. Decorator `@log_calls` that logs every call to `log.info`.
3. Context manager that temporarily changes `os.chdir` and reverts on exit.
4. Function `@lru_cache` memoized recursive `fib(n)`; benchmark vs non-cached.
5. Use `pathlib` to walk a directory and count lines in all `.py` files.

### Medium
6. Build a **thread-safe** counter class and stress-test it with 100 threads.
7. Write an async port scanner (scan 1–1024 on a host concurrently).
8. Decorator that retries a function with exponential backoff on exceptions.
9. Context manager `@contextmanager` that suppresses a specific exception.
10. Mini ORM: class `Model` + `@classmethod from_row` backed by sqlite3.
11. `cProfile` a brute-force prime checker; replace with sieve; benchmark improvement.
12. Write property-based tests for a `deque` implementation using `hypothesis`.

### Hard
13. Implement a `ThreadPool` from scratch using `queue.Queue` and `threading.Thread`.
14. Build an event-loop clone (simplified) using generators.
15. Async web crawler with a bounded queue, concurrency limit, and politeness delay.
16. Write a pytest plugin that adds a custom marker `@pytest.mark.slow`.
17. Implement a publish/subscribe system with both sync and async subscribers.

---

## Mini-projects

### Project 7 — Async Web Scraper
**Difficulty:** Hard | **Time:** 15–20 hours
**Features:**
- Crawl a site, respect `robots.txt`
- Concurrency limit (`asyncio.Semaphore`) and politeness delay
- Persist scraped data to SQLite via SQLAlchemy
- Resume-able (checkpoints every N pages)
- Structured logging + CLI via `argparse`
- Full pytest suite with mocked HTTP responses

**Tools:** `aiohttp`, `asyncio`, `SQLAlchemy`, `argparse`, `pytest`, `structlog`.
**Expected outcome:** Production-level async Python with persistence, retries, and tests.

---

### Project 8 — REST API (Flask + SQLAlchemy + JWT)
**Difficulty:** Hard | **Time:** 20–25 hours
**Features:**
- CRUD for a resource (e.g., notes, tasks, books)
- User registration + login with hashed passwords (`argon2`/`bcrypt`)
- JWT authentication
- Pagination, filtering, sorting
- OpenAPI docs (Flask-Smorest or FastAPI)
- Dockerfile + `docker-compose.yml` with Postgres
- CI via GitHub Actions: lint + tests + coverage

**Tools:** `Flask` (or `FastAPI`), `SQLAlchemy`, `Alembic`, `pytest`, `Docker`, `GitHub Actions`.
**Expected outcome:** A real deployable service. This goes at the top of your CV.

---

### Project 9 — ETL Pipeline
**Difficulty:** Hard | **Time:** 15–20 hours
**Features:**
- Extract from a public API (e.g., a finance or weather API)
- Transform with Pandas (cleaning, joins, aggregations)
- Load into PostgreSQL
- Orchestrated by a scheduled task (cron or APScheduler)
- Tests for each stage
- Dashboard output as Markdown or CSV

**Tools:** `pandas`, `requests`, `SQLAlchemy`, `APScheduler`, `pytest`.
**Expected outcome:** You can engineer a real pipeline, not just a script.

---

## Common advanced mistakes

| Mistake | Fix |
|---------|-----|
| Using `time.sleep` inside `async def` | Use `await asyncio.sleep` |
| Forgetting `@functools.wraps` in decorators | Always add it — preserves name + doc + signature |
| Passing mutable state across threads without a lock | Use `threading.Lock` or a `queue.Queue` |
| Using threads for CPU work (expecting speedup) | Use `multiprocessing` — threads share the GIL |
| Running `asyncio.run` inside an already-running loop | Use `await` or `asyncio.create_task` instead |
| Building SQL with f-strings from user input | Always parameterize: `execute("... ?", (val,))` |
| Silencing exceptions in production | Log with `exc_info=True` even if re-raising |
| Testing the framework instead of your code | Mock network, DB, time — test *your* logic |
| Premature optimization | Profile first, optimize the 3 hottest lines |
| Catching `Exception` instead of the specific class | Narrow exception types — don't hide bugs |

---

## Practice platforms

- **LeetCode** Medium/Hard — prepare interview muscle.
- **HackerRank 30-days-of-code**
- **Codewars 3–2 kyu**
- Contribute a small PR to an open-source Python project (look for `good first issue` label on GitHub).

---

## Resources

**Books:**
- *Fluent Python* (2nd ed.) — chapters 10–24
- *High Performance Python* — Gorelick & Ozsvald
- *Architecture Patterns with Python* — Percival & Gregory (DDD, TDD)

**Docs / articles:**
- `asyncio` docs — read once, re-read after each async project
- Real Python — decorators, async, testing
- Raymond Hettinger's PyCon talks (YouTube) — canonical

**Tools:**
- `mypy`, `ruff`, `black`, `pre-commit`
- `rich` — gorgeous terminal output
- `tenacity` — retry library
- `structlog` — structured logging

---

## Phase 3 checklist

**Knowledge**
- [ ] I can explain iterators vs iterables vs generators.
- [ ] I can write a decorator with and without arguments.
- [ ] I can write a class-based AND generator-based context manager.
- [ ] I can explain the GIL and its implications.
- [ ] I know when to pick threads vs processes vs asyncio.
- [ ] I can read and write type hints including `Optional`, `Callable`, `TypeVar`.
- [ ] I can describe the difference between `==` and `is`, mutable default args, and late-binding closures.

**Skills**
- [ ] I can write an async HTTP client that fans out 1000 requests safely.
- [ ] I can profile a program and identify the hot path.
- [ ] I can design a small schema in SQLAlchemy and run migrations.
- [ ] I can configure `logging` correctly in both applications and libraries.
- [ ] I can write tests with fixtures, mocks, and parametrization.
- [ ] I can type-check my code with `mypy --strict`.

**Portfolio**
- [ ] Async web scraper published with README + tests.
- [ ] REST API published, Dockerized, CI green.
- [ ] ETL pipeline published with Pandas + Postgres.
- [ ] mypy strict mode passes on at least one project.
- [ ] At least one open-source PR merged.

➡ When all boxes are ticked, open [`04_phase_expert.md`](04_phase_expert.md).
