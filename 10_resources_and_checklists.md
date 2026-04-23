# Resources & Expert Mastery Checklist

> Curated resources (books, courses, docs, tools) and the **Expert Mastery Checklist** — use it as your north star.

---

## Table of contents

1. [Official & primary docs](#1-official--primary-docs)
2. [Best free resources](#2-best-free-resources)
3. [Recommended books by stage](#3-recommended-books-by-stage)
4. [Courses and video series](#4-courses-and-video-series)
5. [Essential tools](#5-essential-tools)
6. [Communities & staying current](#6-communities--staying-current)
7. [Final Expert Mastery Checklist](#7-final-expert-mastery-checklist)
8. [Career launch checklist](#8-career-launch-checklist)

---

## 1. Official & primary docs

These should be your **first stop** for any question — treat them like a dictionary.

- **Python language & stdlib docs:** <https://docs.python.org/3/>
  - *Tutorial* — read once cover to cover
  - *Library reference* — the section you'll come back to forever
  - *Language reference* — formal definition
  - *What's New* — read for every minor release, great for staying current
- **PEP index:** <https://peps.python.org/> — authoritative language proposals
  - Must-read PEPs: 8 (style), 20 (Zen), 257 (docstrings), 484 (type hints), 492 (async), 572 (walrus), 634–636 (match)
- **pip / packaging:** <https://packaging.python.org/>
- **pytest:** <https://docs.pytest.org/>
- **SQLAlchemy 2.0:** <https://docs.sqlalchemy.org/en/20/>
- **FastAPI:** <https://fastapi.tiangolo.com/>
- **Django:** <https://docs.djangoproject.com/>
- **NumPy:** <https://numpy.org/doc/>
- **Pandas:** <https://pandas.pydata.org/docs/>
- **Scikit-learn user guide:** <https://scikit-learn.org/stable/user_guide.html>
- **PyTorch tutorials:** <https://pytorch.org/tutorials/>

---

## 2. Best free resources

### Tutorials & sites
- **Real Python** — <https://realpython.com/> (mix of free + paid; free tier is excellent)
- **Python Tutor** — <https://pythontutor.com/> (visual step-through)
- **Automate the Boring Stuff** — <https://automatetheboringstuff.com/> (full book free online)
- **CPython internals** — <https://realpython.com/cpython-source-code-guide/>
- **MIT OCW 6.0001** — "Introduction to Computer Science in Python" (free)
- **CS50P (Harvard)** — <https://cs50.harvard.edu/python/> (free)
- **Full Stack Python** — <https://www.fullstackpython.com/> (deployment + DevOps)
- **Test & Code podcast** — Brian Okken

### YouTube channels
- **Corey Schafer** — OOP, Django, Flask, Git (beginner → intermediate)
- **ArjanCodes** — design patterns, architecture
- **mCoding (James Murphy)** — Python internals, deep content
- **Tech With Tim** — projects
- **Anthony Shaw / Pycon talks** — performance + internals
- **NeetCode** — interviews
- **Raymond Hettinger PyCon talks** — idiomatic Python (watch all)

### Newsletters
- **Python Weekly** — <https://www.pythonweekly.com/>
- **PyCoder's Weekly** — <https://pycoders.com/>
- **Real Python newsletter**

---

## 3. Recommended books by stage

### Beginner
- *Python Crash Course* (3rd ed.) — **Eric Matthes** ⭐ best for newcomers
- *Automate the Boring Stuff with Python* — **Al Sweigart** ⭐ practical, free online
- *Think Python* — Allen Downey (free PDF)

### Intermediate
- *Fluent Python* (2nd ed.) — **Luciano Ramalho** ⭐ the canonical Python book
- *Effective Python* (3rd ed.) — **Brett Slatkin** ⭐ 125 best practices
- *Python Tricks* — Dan Bader
- *Serious Python* — Julien Danjou

### Advanced
- *High Performance Python* (2nd ed.) — Gorelick & Ozsvald
- *Architecture Patterns with Python* — **Harry Percival & Bob Gregory** ⭐ (DDD, TDD, events)
- *Python Distilled* — **David Beazley**
- *Robust Python* — Patrick Viafore (type hints & maintainability)

### Expert / cross-cutting
- *Designing Data-Intensive Applications* — **Martin Kleppmann** ⭐ required reading
- *Clean Architecture* — Robert C. Martin
- *The Pragmatic Programmer* (20th anniversary) — Hunt & Thomas
- *Refactoring* (2nd ed.) — Martin Fowler
- *System Design Interview, Vol. 1 & 2* — Alex Xu
- *Building Machine Learning Powered Applications* — Emmanuel Ameisen
- *Designing Machine Learning Systems* — Chip Huyen

---

## 4. Courses and video series

### Paid (the few worth paying for)
- **Talk Python Training** — Michael Kennedy (excellent Django, async, etc.)
- **Real Python membership** — deep dives with videos
- **fast.ai** — "Practical Deep Learning for Coders" (free, world-class for ML)
- **Educative.io** — system design path
- **Pluralsight** — broad library, good for specific skills

### Free university courses
- **Harvard CS50P** — Introduction to Python Programming
- **MIT 6.100L / 6.0001** — Intro to CS with Python (YouTube + OCW)
- **Princeton "Algorithms"** (Sedgewick) — Coursera, not Python but foundational

### Conference talks (watch 3 per month)
- PyCon US, EuroPython, PyCon UK, PyData, SciPy
- Search YouTube "PyCon <topic>" — free, high quality

---

## 5. Essential tools

### Editor / IDE
- **VS Code** + Python + Pylance + Ruff extensions (recommended)
- **PyCharm** Professional (heavy but full-featured; free Community edition covers most needs)
- **Cursor** — AI-first VS Code fork

### Terminal tools
- **bat** — prettier `cat`
- **ripgrep (rg)** — faster `grep`
- **fd** — faster `find`
- **httpie** — human-friendly `curl`
- **jq** — JSON processing
- **tmux** — terminal multiplexer

### Python tooling
- **uv** or **poetry** — package management
- **pipx** — install CLI tools in isolated envs (`pipx install black`)
- **ruff** — lint + format (replaces flake8, isort, pyupgrade, and black)
- **mypy** — static type checker
- **pytest** + **pytest-cov** + **hypothesis**
- **pre-commit** — git hooks
- **ipython** — better REPL
- **jupyter** / **jupyterlab** — notebooks
- **rich** — pretty terminal output
- **typer** / **click** — CLI frameworks

### DevOps
- **Docker** + **docker-compose**
- **GitHub Actions** — CI/CD
- **Terraform** — infrastructure as code (optional)
- **Makefile** or **just** — task running

### Productivity
- **GitHub** — code + issues + PRs
- **Linear / GitHub Projects** — task tracking
- **Obsidian / Notion** — note-taking
- **Anki** — spaced-repetition flashcards for syntax recall

---

## 6. Communities & staying current

### Forums / Q&A
- **Python Discord** — <https://pythondiscord.com/> (very active, welcoming)
- **r/learnpython** and **r/Python** on Reddit
- **Stack Overflow** — search first, ask well
- **Python Forum** — <https://python-forum.io/>

### Conferences
- **PyCon US** (May), **EuroPython** (Jul), **PyCon UK** (Sep), **PyData** events year-round
- Attend a local meetup — the "Python <YourCity>" group on Meetup.com

### Following the language
- **Python Steering Council updates** — <https://peps.python.org/>
- **Release notes:** <https://docs.python.org/3/whatsnew/>
- **Talk Python podcast** — weekly
- **Python Bytes podcast** — news roundup

### Follow people on social media
Worth a follow (X/Twitter/Mastodon/Bluesky):
- Raymond Hettinger, Brett Cannon, Guido van Rossum, Luciano Ramalho, David Beazley, Anthony Shaw, Will McGugan (Rich/Textual), Sebastián Ramírez (FastAPI), Michael Kennedy (Talk Python)

---

## 7. Final Expert Mastery Checklist

Treat this as the **acceptance test** for the whole roadmap. When every box is ticked, you are a **genuinely senior Python engineer**.

### Language mastery
- [ ] I can read a 1000-line Python file and summarize it in 60 seconds.
- [ ] I can write idiomatic Python without hitting documentation for the common cases.
- [ ] I know what truthiness, `is`, `==`, mutable defaults, and closures do — and why they trip people up.
- [ ] I understand the GIL and its real-world implications.
- [ ] I can explain iterators, generators, coroutines, decorators, context managers, and descriptors clearly enough to teach a junior.
- [ ] I can write a metaclass (but rarely need to).
- [ ] I can read and modify CPython's standard library source.
- [ ] I use type hints routinely and run `mypy --strict`.

### Standard library fluency
- [ ] I know `collections`, `itertools`, `functools`, `contextlib`, `pathlib`, `datetime`, `argparse`, `re`, `logging`, `asyncio` cold.
- [ ] I know `dataclasses`, `enum`, `typing`, `abc`.
- [ ] I've read at least one `stdlib` source file all the way through.

### Engineering practices
- [ ] I write tests for new code — unit + integration — using pytest, fixtures, and mocks.
- [ ] I use property-based testing (hypothesis) where appropriate.
- [ ] I profile before optimizing, with `cProfile`, `line_profiler`, `tracemalloc`.
- [ ] I configure `logging` properly in libraries vs applications.
- [ ] I package projects with `pyproject.toml` and publish to PyPI.
- [ ] I run `ruff` + `mypy` + tests in CI on every PR.
- [ ] I write commit messages that explain *why*.

### Architecture
- [ ] I can design a small service end-to-end: API, DB schema, tests, Docker, CI/CD.
- [ ] I understand Repository, Unit of Work, Dependency Injection, Strategy, Observer.
- [ ] I can pick between monolith, modular monolith, and microservices — and justify the choice.
- [ ] I can design a read-heavy vs write-heavy system appropriately.
- [ ] I know when to reach for Redis vs a DB index vs a bigger instance.
- [ ] I can spot and fix an N+1 query.
- [ ] I implement graceful shutdown, idempotency, and retries in jobs.

### Production readiness
- [ ] My services emit **structured logs**.
- [ ] My services expose **/healthz** + **/readyz** + **Prometheus metrics**.
- [ ] My services have alerts on p99 latency, error rate, and saturation.
- [ ] My secrets are never in the repo.
- [ ] My deploys are zero-downtime.
- [ ] I can read a production incident timeline and contribute to the post-mortem.

### Concurrency
- [ ] I know when to use threads vs processes vs asyncio.
- [ ] I can write an `asyncio` program that fans out 1000 requests with a semaphore.
- [ ] I never block the event loop.
- [ ] I know the pitfalls of shared mutable state and prefer queues / messages.

### Data & ML (if on relevant track)
- [ ] I use pandas fluently for 100k-row datasets; reach for Polars / DuckDB for bigger.
- [ ] I can build a scikit-learn pipeline with `ColumnTransformer` + CV.
- [ ] I can fine-tune a small Transformer with Hugging Face.
- [ ] I can serve a model behind a FastAPI endpoint in a Docker container.
- [ ] I track experiments with MLflow or W&B.

### Soft skills & ownership
- [ ] I can write clear technical documentation (a good README, ADR, design doc).
- [ ] I can review code — find bugs, suggest refactors, explain *why*.
- [ ] I can explain a technical concept to a non-technical stakeholder.
- [ ] I can scope a 2-week project, split it into weekly goals, and deliver.
- [ ] I contribute to open source — not just consume it.

### Portfolio
- [ ] At least 10 projects on GitHub (README + tests).
- [ ] At least 3 projects deployed with public URLs.
- [ ] At least 1 package published on PyPI (even a simple one).
- [ ] At least 3 meaningful open-source PRs merged.
- [ ] A personal site or blog with 5+ technical posts.

---

## 8. Career launch checklist

Once the mastery checklist is ≥ 80% complete, start the job hunt.

### CV / résumé
- [ ] 1 page (2 if you have 10+ years of experience).
- [ ] Top of the CV: 3–5 highlighted projects with outcomes ("reduced API p99 latency 45%").
- [ ] Technologies explicit and honest — no "expert" in things you used once.
- [ ] Links to GitHub, portfolio site, LinkedIn, capstone URLs.

### GitHub profile
- [ ] Profile README with a brief intro, top skills, link to portfolio.
- [ ] 6 **pinned** repos showing best work — each with screenshots + README.
- [ ] Green contribution graph for the last 6 months.

### LinkedIn
- [ ] Professional headshot.
- [ ] Headline with role + stack ("Python Engineer — FastAPI / Postgres / AWS").
- [ ] About section tells a story, not a list.
- [ ] Projects + capstones linked.

### Networking
- [ ] Attend 1 meetup or conference talk a month.
- [ ] Publish 1 blog post / thread / newsletter issue per month.
- [ ] Connect with 5 engineers at companies you'd like to work at.
- [ ] Maintain one genuine open-source contribution.

### Apply
- [ ] Track applications in a spreadsheet (company, role, date, contact, status).
- [ ] Tailor CV per role (30 min edit, not a rewrite).
- [ ] Aim for 20–40 applications/week in an active search.
- [ ] Budget 1 hour a day for practice + mock interviews alongside applying.

---

## One final word

The difference between the developer who plateaus at junior and the one who reaches senior is **not talent**. It is:

1. **Consistency** — showing up daily for 18–24 months.
2. **Shipping** — finishing projects, not starting them.
3. **Reading code** — far more than writing it.
4. **Asking "why does this work?"** — not just "does this work?"

You already have a full roadmap. You have exercises, projects, checklists, interview prep, and a final target. There is nothing else to research. There is only one thing left to do:

**Open [`01_phase_beginner.md`](01_phase_beginner.md) and start Week 1.**

See you at the expert checklist in 6 months.
