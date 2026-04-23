# Python Mastery Roadmap — Zero to Expert

> A complete, structured, industry-focused curriculum to take you from **absolute beginner** to **job-ready expert Python developer**.
> Estimated full duration: **5–6 months** at 2–3 hours/day, or **3 months** at full-time pace (6+ hours/day).

---

## How to use this roadmap

1. **Follow the phases in order.** Each phase builds on the previous one.
2. **Do not skip exercises or projects.** Reading != learning. Typing code and debugging is where skill is built.
3. **One file per week** — read the phase file, then follow the matching week in `05_weekly_study_plan.md`.
4. **Commit your code to GitHub from day one.** Employers look at portfolios, not certificates.
5. **Revisit earlier phases.** Re-reading Phase 1 after Phase 3 will feel completely different — that is real learning.

---

## File index

| # | File | Purpose |
|---|------|---------|
| 0 | [`python_mastery_roadmap.md`](python_mastery_roadmap.md) | This file — master index and overview |
| 1 | [`01_phase_beginner.md`](01_phase_beginner.md) | Phase 1 — Beginner (Weeks 1–6) |
| 2 | [`02_phase_intermediate.md`](02_phase_intermediate.md) | Phase 2 — Intermediate (Weeks 7–12) |
| 3 | [`03_phase_advanced.md`](03_phase_advanced.md) | Phase 3 — Advanced (Weeks 13–18) |
| 4 | [`04_phase_expert.md`](04_phase_expert.md) | Phase 4 — Expert (Weeks 19–24) |
| 5 | [`05_weekly_study_plan.md`](05_weekly_study_plan.md) | 24-week day-by-day schedule |
| 6 | [`06_projects.md`](06_projects.md) | 10+ projects + 5 portfolio capstones |
| 7 | [`07_libraries_and_tools.md`](07_libraries_and_tools.md) | NumPy, Pandas, Flask, Django, Selenium, sklearn, TF |
| 8 | [`08_specialization_tracks.md`](08_specialization_tracks.md) | Web / Data Science / ML / Automation tracks |
| 9 | [`09_interview_preparation.md`](09_interview_preparation.md) | Interview questions, problem solving, system design |
| 10 | [`10_resources_and_checklists.md`](10_resources_and_checklists.md) | Courses, docs, tools, expert mastery checklist |

---

## Four-phase overview

### Phase 1 — Beginner (Weeks 1–6) • ~80 hours
**Goal:** Write small programs confidently. Understand variables, control flow, functions, and the core data structures.

- Python installation, interpreter, REPL, IDEs (VS Code, PyCharm)
- Variables, data types, operators, type conversion
- Strings, `f`-strings, indexing and slicing
- Lists, tuples, sets, dictionaries
- `if` / `elif` / `else`, `for`, `while`, `break`, `continue`, `match`
- Functions, arguments (positional, keyword, `*args`, `**kwargs`), scope, lambdas
- Basic file I/O (`open`, `read`, `write`, `with`)
- Simple error handling (`try`, `except`)
- Running scripts from the command line

**Deliverable:** 3 mini-projects (calculator, to-do list CLI, number-guessing game).

---

### Phase 2 — Intermediate (Weeks 7–12) • ~100 hours
**Goal:** Write clean, object-oriented, modular Python. Use the standard library like a professional.

- Object-Oriented Programming (classes, inheritance, `__init__`, `__str__`, `__repr__`, `@classmethod`, `@staticmethod`, `@property`)
- Advanced error handling, custom exceptions, `finally`, exception chaining
- Modules, packages, `__init__.py`, relative vs absolute imports
- Virtual environments (`venv`), `pip`, `requirements.txt`
- Working with JSON, CSV, Pickle
- `collections` (`Counter`, `defaultdict`, `deque`, `namedtuple`), `itertools`, `functools`
- Regular expressions (`re`)
- `datetime`, `pathlib`, `os`, `sys`, `argparse`
- Introduction to testing with `unittest` and `pytest`
- Git & GitHub fundamentals

**Deliverable:** 3 projects (weather CLI with API, CSV report generator, Markdown-to-HTML converter).

---

### Phase 3 — Advanced (Weeks 13–18) • ~120 hours
**Goal:** Write idiomatic, performant, concurrent Python. Understand what happens *under the hood*.

- Iterators, generators, `yield`, generator expressions
- Decorators (function + class), `functools.wraps`
- Context managers (`with`, `__enter__`/`__exit__`, `contextlib`)
- Type hints, `typing`, `mypy`, `dataclasses`, `pydantic`
- Concurrency: `threading`, `multiprocessing`, the GIL
- Async programming: `asyncio`, `async`/`await`, `aiohttp`
- Networking: sockets, HTTP clients (`requests`, `httpx`)
- Database access: SQLite, PostgreSQL, SQLAlchemy ORM
- Performance profiling: `cProfile`, `timeit`, `memory_profiler`
- Logging (`logging` module — the right way)
- Advanced testing: fixtures, mocks, parametrization, coverage

**Deliverable:** 3 projects (async web scraper, REST API with Flask + SQLAlchemy, automated ETL pipeline).

---

### Phase 4 — Expert (Weeks 19–24) • ~120 hours
**Goal:** Design systems. Ship production software. Specialize.

- Metaclasses, descriptors, `__slots__`, attribute lookup rules
- Abstract base classes (`abc`), protocols, duck typing vs structural typing
- Design patterns in Python (Singleton, Factory, Strategy, Observer, Adapter)
- Packaging & distribution: `pyproject.toml`, `setuptools`, `poetry`, PyPI publication
- CI/CD with GitHub Actions
- Docker, containerization, Docker Compose
- Cloud deployment (AWS / GCP / Azure basics)
- Writing C extensions / using `ctypes` / Cython / PyO3
- Architecture: monolith vs microservices, event-driven design
- Observability: structured logging, metrics, tracing (OpenTelemetry)
- Choose a specialization track:
  - **Web** → Django + DRF + PostgreSQL + Redis + Celery
  - **Data Science** → Advanced Pandas, Dask, Jupyter, statistics
  - **ML / AI** → Scikit-learn, PyTorch, TensorFlow, MLOps
  - **Automation** → Selenium, Playwright, Airflow, RPA

**Deliverable:** 2 portfolio capstones + 1 open-source contribution.

---

## Core Python coverage checklist

| Area | Covered in |
|------|------------|
| Basics (variables, types, I/O) | Phase 1 |
| Data structures (list, dict, set, tuple) | Phase 1 |
| Control flow | Phase 1 |
| Functions & scope | Phase 1 |
| OOP | Phase 2 |
| File + error handling | Phase 2 |
| Modules & packages | Phase 2 |
| Iterators, generators, decorators | Phase 3 |
| Context managers, type hints | Phase 3 |
| Concurrency (threads, processes) | Phase 3 |
| `async` / `await` | Phase 3 |
| Metaclasses, descriptors, patterns | Phase 4 |
| Packaging, CI/CD, Docker | Phase 4 |

---

## Libraries & tools coverage

| Domain | Libraries | Covered in |
|--------|-----------|------------|
| Data manipulation | **NumPy, Pandas** | Phase 3 + `07_libraries_and_tools.md` |
| Visualization | **Matplotlib, Seaborn, Plotly** | `07_libraries_and_tools.md` |
| Web (micro) | **Flask, FastAPI** | Phase 3 + `07_libraries_and_tools.md` |
| Web (full) | **Django, DRF** | Phase 4 + `08_specialization_tracks.md` |
| Automation | **Selenium, Playwright, Requests** | Phase 3 + `08_specialization_tracks.md` |
| AI / ML | **Scikit-learn, TensorFlow, PyTorch** | Phase 4 + `08_specialization_tracks.md` |
| Testing | **pytest, hypothesis, coverage** | Phase 3 |
| Dev tools | **black, ruff, mypy, pre-commit** | Phase 3–4 |

---

## Study plan at a glance

| Pace | Hours/week | Full roadmap |
|------|------------|--------------|
| Casual | 10 h | ~6 months |
| Steady (recommended) | 15 h | ~5 months |
| Intensive | 25 h | ~3 months |
| Full-time bootcamp | 40 h | ~2 months |

A **daily recommendation** of **2 hours study + 1 hour coding practice** is the sweet spot. See `05_weekly_study_plan.md` for the detailed schedule.

---

## Golden rules

1. **Code every day.** Even 20 minutes of consistent coding beats 5 hours on Saturday.
2. **Build > watch.** One built project teaches more than ten tutorials.
3. **Read error messages.** The traceback tells you exactly what went wrong, in order.
4. **Use the REPL.** When you're unsure how something works, type it into `python` and find out.
5. **Read other people's code.** Open the CPython source, skim `requests` library, read `flask`.
6. **Write tests.** Future-you will thank present-you.
7. **Type hints from day one.** They catch bugs, document code, and make refactoring safe.
8. **Git commit small and often.** A clean history is a professional habit.
9. **Ask good questions.** Describe what you expected, what happened, and what you already tried.
10. **Teach what you learn.** Explaining a concept on a blog post or to a friend is the fastest way to master it.

---

## Next steps

➡ Open [`01_phase_beginner.md`](01_phase_beginner.md) and start Week 1.
➡ Keep [`05_weekly_study_plan.md`](05_weekly_study_plan.md) open on the side as your daily guide.
➡ Track progress with the checklists at the end of each phase file.

Good luck. Show up every day and in 6 months you will not recognize your own code.
