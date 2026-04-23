# 24-Week Weekly Study Plan

> A practical schedule to complete the roadmap in **6 months** at **~15 hours per week** (≈ 2 hours per weekday + 2.5 hours each weekend day).

**Adjustment guide**

| Pace | Weekly hours | Total duration |
|------|--------------|----------------|
| Casual | 10 h | 8 months |
| **Steady (this plan)** | **15 h** | **6 months** |
| Intensive | 25 h | ~3.5 months |
| Full-time | 40 h | ~2 months |

---

## Daily template (the rhythm)

| Block | Duration | Activity |
|-------|----------|----------|
| Morning / energy peak | 60 min | **Study** the concept of the day (read + notes + REPL) |
| Mid-day / afternoon | 45 min | **Code**: exercises for today's topic |
| Evening (2–3x/week) | 60 min | **Project**: advance the current mini-project |
| Before bed (optional) | 15 min | **Review**: re-read notes, flashcards |

**Rule:** If you miss a day, do NOT double up. Just continue the next day. Consistency beats bursts.

---

## Phase 1 — Beginner (Weeks 1–6)

### Week 1 — Setup & first contact
- **Mon:** Install Python, VS Code, Git. Run REPL. "Hello, world."
- **Tue:** Variables, numeric types, type conversion.
- **Wed:** Strings — indexing, slicing, f-strings.
- **Thu:** Booleans, operators, truthiness.
- **Fri:** `input()`, `print()`, basic CLI.
- **Sat:** Exercises 1–10 from Phase 1.
- **Sun:** Review + journal: "What did I learn this week?"

### Week 2 — Data structures part 1
- **Mon:** Lists — creation, indexing, common methods.
- **Tue:** List mutation, sorting, copying.
- **Wed:** Tuples, unpacking, when to use them.
- **Thu:** Sets — uniqueness, operations.
- **Fri:** Dictionaries — `get`, `items`, `keys`, `values`.
- **Sat:** Exercises 11–20.
- **Sun:** Start **Project 1 — CLI Calculator**.

### Week 3 — Control flow & loops
- **Mon:** `if` / `elif` / `else` branching, nesting.
- **Tue:** `for` loops, `range`, `enumerate`, `zip`.
- **Wed:** `while` loops, `break`, `continue`.
- **Thu:** `else` on loops, `match` statement.
- **Fri:** Finish **Project 1**. Push to GitHub.
- **Sat:** Exercises 21–25 (harder).
- **Sun:** Review week. Re-do one exercise without looking.

### Week 4 — Functions deep dive
- **Mon:** Defining functions, return values, docstrings.
- **Tue:** Positional, default, keyword arguments.
- **Wed:** `*args`, `**kwargs`, unpacking.
- **Thu:** Scope (LEGB), `global`, `nonlocal`.
- **Fri:** Lambdas, `sorted(key=...)`, `map`, `filter`.
- **Sat:** Start **Project 2 — CLI To-Do List** (modeling + CRUD).
- **Sun:** Continue Project 2 — add JSON persistence.

### Week 5 — Files, errors, and polish
- **Mon:** `open`, read/write/append modes, `with` statement.
- **Tue:** JSON basics (`json.dump`, `json.load`).
- **Wed:** Exceptions — `try/except/else/finally`.
- **Thu:** Raising exceptions, specific exception types.
- **Fri:** Finish **Project 2**. Write a README.
- **Sat:** Start **Project 3 — Number Guessing Game**.
- **Sun:** Finish Project 3 with leaderboard persistence.

### Week 6 — Consolidation
- **Mon–Wed:** Re-read [`01_phase_beginner.md`](01_phase_beginner.md), fill in any gaps.
- **Thu:** Pick 5 exercises from Exercism and complete them from scratch.
- **Fri:** Review Phase 1 checklist. Mark complete boxes.
- **Sat:** Optional stretch: refactor Projects 1–3 into functions/modules.
- **Sun:** Publish a short blog post or GitHub README: "What I learned in 6 weeks of Python." Move on to Phase 2.

---

## Phase 2 — Intermediate (Weeks 7–12)

### Week 7 — OOP foundations
- **Mon:** Classes, `__init__`, `self`, attributes.
- **Tue:** Methods, class vs instance attributes.
- **Wed:** `@classmethod`, `@staticmethod`, `@property`.
- **Thu:** Simple class hierarchy — refactor Project 2 (To-Do) into a `Task` class.
- **Fri:** Write tests for your `Task` class using `pytest`.
- **Sat–Sun:** Exercises 1–5 from Phase 2.

### Week 8 — OOP deep dive
- **Mon:** Inheritance, `super()`, method overriding.
- **Tue:** Multiple inheritance, MRO, mixins.
- **Wed:** Dunder methods — `__repr__`, `__str__`, `__eq__`, `__len__`.
- **Thu:** `@dataclass` — refactor your classes.
- **Fri:** Exercises 6–10.
- **Sat–Sun:** Design + start **Project 4 — Weather CLI**.

### Week 9 — Modules, packages, environments
- **Mon:** Modules, `import`, `__name__ == "__main__"`.
- **Tue:** Packages, `__init__.py`, absolute vs relative imports.
- **Wed:** `venv` + `pip` + `requirements.txt`.
- **Thu:** Finish Project 4 — deploy-ready repo with README.
- **Fri:** Intro to Git branches and pull requests.
- **Sat–Sun:** Publish Project 4. Open a PR on a tiny open-source repo (even typo fix).

### Week 10 — The standard library power tour
- **Mon:** `collections` — `Counter`, `defaultdict`, `deque`, `namedtuple`.
- **Tue:** `itertools` — `chain`, `combinations`, `groupby`, `islice`.
- **Wed:** `functools` — `lru_cache`, `reduce`, `partial`, `wraps`.
- **Thu:** `datetime`, `pathlib`.
- **Fri:** `argparse` — build a CLI from scratch.
- **Sat–Sun:** Start **Project 5 — CSV Report Generator**.

### Week 11 — Regex, testing, Git
- **Mon:** Regex basics — `re.match`, `re.findall`, `re.sub`.
- **Tue:** Regex patterns — character classes, groups, greedy vs lazy.
- **Wed:** `pytest` — fixtures, parametrize, `conftest.py`.
- **Thu:** Coverage and pytest plugins.
- **Fri:** Finish Project 5 with tests + CI on GitHub Actions.
- **Sat–Sun:** Exercises 11–18.

### Week 12 — Markdown → HTML project & consolidation
- **Mon–Wed:** Build **Project 6 — Markdown → HTML converter**.
- **Thu:** Write pytest suite for every syntax rule.
- **Fri:** Refactor Projects 4–6 to use `pathlib`, type hints, and `logging`.
- **Sat:** Phase 2 checklist review.
- **Sun:** Short blog / thread: "6 patterns I learned in Phase 2." Move to Phase 3.

---

## Phase 3 — Advanced (Weeks 13–18)

### Week 13 — Iterators, generators, decorators
- **Mon:** Iteration protocol — `__iter__`, `__next__`, `StopIteration`.
- **Tue:** Generator functions, `yield`, pipelines.
- **Wed:** Decorators — logging, timing, retry.
- **Thu:** Decorators with arguments, class decorators.
- **Fri:** Context managers — class-based and `@contextmanager`.
- **Sat–Sun:** Exercises 1–6.

### Week 14 — Type hints + tools
- **Mon:** Basic type hints, `Optional`, `Union`, `|`.
- **Tue:** Generics, `TypeVar`, `Protocol`, `Callable`.
- **Wed:** `mypy --strict` on one of your projects. Fix everything.
- **Thu:** `ruff`, `black`, `pre-commit`. Configure for all projects.
- **Fri:** Add type hints and linting to Projects 4–6.
- **Sat–Sun:** Exercises 7–10.

### Week 15 — Concurrency: threads + processes
- **Mon:** GIL — what it is, what it costs.
- **Tue:** `threading`, `Lock`, `Event`.
- **Wed:** `concurrent.futures.ThreadPoolExecutor`.
- **Thu:** `multiprocessing`, process pools, shared state.
- **Fri:** Benchmark: threads vs processes on I/O-bound vs CPU-bound workloads.
- **Sat–Sun:** Exercises 11–14.

### Week 16 — Async / await
- **Mon:** Coroutines, event loop, `asyncio.run`.
- **Tue:** `gather`, `create_task`, `TaskGroup`, `Semaphore`.
- **Wed:** `aiohttp` basics — build a tiny async client.
- **Thu:** Mix async + sync properly (`run_in_executor`).
- **Fri:** Design **Project 7 — Async Web Scraper**.
- **Sat–Sun:** Build the scraper core.

### Week 17 — Databases, logging, profiling
- **Mon:** SQLite — tables, queries, parameter binding.
- **Tue:** SQLAlchemy 2.0 — models, sessions, queries.
- **Wed:** `logging` configured properly (format, levels, handlers).
- **Thu:** Profiling with `cProfile`, `timeit`, `line_profiler`.
- **Fri:** Finish Project 7 — persistence, logging, tests.
- **Sat–Sun:** Deploy + README.

### Week 18 — REST API project
- **Mon–Tue:** Start **Project 8 — Flask/FastAPI REST API**. Models + endpoints.
- **Wed:** Auth (hashed passwords + JWT).
- **Thu:** Tests for every endpoint.
- **Fri:** Dockerfile + docker-compose with Postgres.
- **Sat:** GitHub Actions CI — lint + test + build image.
- **Sun:** Phase 3 checklist review. Start Phase 4.

---

## Phase 4 — Expert (Weeks 19–24)

### Week 19 — Internals: metaclasses, descriptors, slots
- **Mon:** Classes as objects; `type()` as constructor.
- **Tue:** Descriptors — build a `Positive` validator.
- **Wed:** `__slots__` + memory profiling.
- **Thu:** `abc` and `Protocol`.
- **Fri:** Refactor one project to use descriptors + `Protocol`.
- **Sat–Sun:** Design patterns tour (Singleton, Factory, Strategy, Observer).

### Week 20 — Packaging & CI/CD
- **Mon:** `pyproject.toml`, `build`, `twine`.
- **Tue:** Publish a simple CLI tool to **TestPyPI**.
- **Wed:** GitHub Actions — matrix builds, release pipeline.
- **Thu:** `pre-commit` hooks, semantic versioning.
- **Fri:** Write proper docs (README + `docs/` + Read the Docs).
- **Sat–Sun:** Open 2 PRs on open-source Python projects.

### Week 21 — Docker + cloud deployment
- **Mon:** Dockerfile basics, multi-stage builds.
- **Tue:** docker-compose — API + Postgres + Redis.
- **Wed:** Deploy Project 8 to a cloud provider (Fly.io, Render, or AWS).
- **Thu:** Set up custom domain + HTTPS.
- **Fri:** Configure logging + basic metrics in production.
- **Sat–Sun:** Load test with `locust`; note bottlenecks.

### Week 22 — Start Capstone Project
- **Mon:** Pick 1 capstone from [`04_phase_expert.md`](04_phase_expert.md).
- **Tue–Fri:** Scaffold. Models, endpoints, tests, CI.
- **Sat–Sun:** Continue building. Keep commits small and descriptive.

### Week 23 — Specialization deep dive
- Follow the **chosen track** from [`08_specialization_tracks.md`](08_specialization_tracks.md). Do 3 focused exercises per day.
- Keep advancing the capstone on weekends.

### Week 24 — Finalize + interview prep
- **Mon–Wed:** Polish capstone — README, screenshots, deploy URL.
- **Thu:** Write a blog post about the project.
- **Fri–Sun:** Start interview prep ([`09_interview_preparation.md`](09_interview_preparation.md)) — one topic per day, 3 LeetCode problems per day.

---

## Sustainable habits (non-negotiables)

1. **Commit daily.** Even a typo fix. Seeing your green squares grow is a motivator.
2. **Read one piece of code a week** that was written by someone better than you.
3. **Teach each topic out loud** to a rubber duck, friend, or blog reader.
4. **Track time** (Toggl, a notebook) for the first 4 weeks so you know your real pace.
5. **Walk away when stuck.** Take a 30-minute break. The solution appears in the shower — this is real.
6. **Sleep.** A tired brain writes worse code than a rested one.
7. **Celebrate small wins.** Each finished project is worth a Saturday off.

---

## What "completed" means

Do NOT check a week off just because calendar time has passed. Each week is completed only when:

- ✅ You did at least 80% of the topics
- ✅ You did the exercises (not just read them)
- ✅ You pushed code to GitHub
- ✅ You wrote 3–5 bullets of notes for your future self

If you fall behind, don't skip — slow down the plan. The roadmap is a guide, not a deadline.

---

## Tracking template (copy into a notebook)

```
Week N — Topic
□ Concepts understood
□ Exercises done (n/n)
□ Project advanced — commits made
□ Notes written
Reflection:
- What went well:
- What I struggled with:
- What I'll try next week:
```

➡ Open the matching phase file and start. Good luck.
