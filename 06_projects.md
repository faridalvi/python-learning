# Projects — From First Program to Portfolio Capstones

> 10 graded projects + 5 portfolio capstones. Every project must be **completed, committed, documented, and deployed** (where applicable).

**Rule:** One project teaches more than ten tutorials. Build, get stuck, debug, finish, move on.

---

## How to approach every project

1. **Read the brief fully.** Understand the feature list before writing code.
2. **Sketch the data model** (on paper or in comments). What objects/tables/files do you need?
3. **Build vertically, not horizontally.** Get the simplest end-to-end flow working, then layer features.
4. **Commit every feature.** 10 commits of 20 lines > 1 commit of 200 lines.
5. **Write a real README.** What, install, usage, example output, license.
6. **Write at least one test** per public function or endpoint.
7. **Deploy it** if it has a server. A public URL is 10× more valuable than a screenshot.

---

## Project 1 — CLI Calculator
**Phase:** 1 | **Difficulty:** ⭐ Easy | **Time:** 3–4 h

**Features**
- Supports `+ - * / ** % //`
- Repeatedly prompts until the user types `quit`
- Handles `ZeroDivisionError`, `ValueError`, empty input
- `history` command prints last 10 calculations

**Tools:** Python stdlib only.
**Skills gained:** Input handling, loops, conditionals, functions, exception handling.
**Expected outcome:** A small but working CLI tool, committed to GitHub with a README.

---

## Project 2 — CLI To-Do List
**Phase:** 1 | **Difficulty:** ⭐⭐ Easy–Medium | **Time:** 6–8 h

**Features**
- Add / list / complete / delete tasks
- Priority (low/med/high), due date (optional), tags
- Persists to `~/.todo/tasks.json`
- Filters: `--pending`, `--done`, `--tag work`
- `--export-csv`

**Tools:** `json`, `datetime`, `pathlib`, `argparse`.
**Skills gained:** Data modeling with dicts, persistence, CLI arguments, dates.
**Expected outcome:** A personal productivity tool you can actually use.

---

## Project 3 — Number Guessing Game with Leaderboard
**Phase:** 1 | **Difficulty:** ⭐⭐ Medium | **Time:** 4–6 h

**Features**
- Player picks difficulty (Easy 1–10, Medium 1–100, Hard 1–1000)
- Tracks attempts + time
- Persists top 10 scores to `scores.json`
- Hint system ("warmer/colder", or bit-wise hints on Hard)

**Tools:** `random`, `time`, `json`.
**Skills gained:** Game loop, state management, file persistence.
**Expected outcome:** A complete small game with replayability.

---

## Project 4 — Weather CLI
**Phase:** 2 | **Difficulty:** ⭐⭐⭐ Medium | **Time:** 8–10 h

**Features**
- Fetches current weather + 3-day forecast from an API (OpenWeatherMap or wttr.in)
- Caches responses on disk (TTL 10 min)
- `--units metric|imperial`, `--json`, `--city "Paris"`, `--coords`
- Colorful output with the `rich` library

**Tools:** `requests`, `rich`, `argparse`, `pathlib`, `json`.
**Skills gained:** HTTP APIs, caching, polished CLIs, secrets via env vars.
**Expected outcome:** A reusable tool demonstrating real-world API consumption.

---

## Project 5 — CSV Report Generator
**Phase:** 2 | **Difficulty:** ⭐⭐⭐ Medium | **Time:** 10–12 h

**Features**
- Input: CSV of sales (product, price, quantity, date, region)
- Reports: total revenue per region, top 10 products, monthly trend, anomalies (z-score)
- Output: pretty text + JSON; optional Markdown report
- Full `pytest` suite (at least 10 tests), 80% coverage

**Tools:** `csv`, `collections`, `datetime`, `statistics`, `pytest`, `argparse`.
**Skills gained:** Realistic ETL, aggregation, test-driven discipline.
**Expected outcome:** A portfolio piece you can show to a data-minded employer.

---

## Project 6 — Markdown → HTML Converter
**Phase:** 2 | **Difficulty:** ⭐⭐⭐ Medium–Hard | **Time:** 12–15 h

**Features**
- Headings (`#` → `<h1>` through `######`)
- Bold, italic, inline code, links, images
- Unordered and ordered lists (nested)
- Code blocks (fenced ```` ``` ```` with optional language hint)
- Blockquotes
- Watch mode — rebuilds on file save
- Tests for every rule

**Tools:** `re`, `pathlib`, `pytest`, `watchdog`.
**Skills gained:** Parsers with regex, state machines, test-first design.
**Expected outcome:** A small static-site component — you'll understand what `markdown2` does internally.

---

## Project 7 — Async Web Scraper
**Phase:** 3 | **Difficulty:** ⭐⭐⭐⭐ Hard | **Time:** 15–20 h

**Features**
- Given a seed URL, crawl same-domain pages
- Honors `robots.txt` and a `--max-pages` limit
- Concurrency limit via `asyncio.Semaphore` + politeness delay
- Persists pages + metadata to SQLite via SQLAlchemy
- Resume-able (state checkpoint every N pages)
- Structured logs via `structlog`
- Pytest suite with mocked HTTP responses (`aioresponses`)

**Tools:** `aiohttp`, `asyncio`, `SQLAlchemy`, `structlog`, `pytest`.
**Skills gained:** Production-grade async, retries, persistence, mocking.
**Expected outcome:** A real crawler you could adapt for any site.

---

## Project 8 — REST API: Notes or Tasks Service
**Phase:** 3 | **Difficulty:** ⭐⭐⭐⭐ Hard | **Time:** 20–25 h

**Features**
- CRUD for a resource (notes, tasks, links — pick one)
- Users with email/password (hashed with `argon2`)
- JWT auth (`PyJWT`)
- Pagination, filtering, sorting
- OpenAPI docs (FastAPI auto, or Flask-Smorest)
- Postgres via SQLAlchemy + Alembic migrations
- Dockerfile + `docker-compose.yml`
- GitHub Actions: lint + mypy + pytest + build image
- Deploy to Fly.io / Render / Railway

**Tools:** `FastAPI` (or `Flask`), `SQLAlchemy`, `Alembic`, `pytest`, `Docker`, `GitHub Actions`.
**Skills gained:** Real web engineering — auth, DB, CI/CD, deployment.
**Expected outcome:** A live public URL with interactive docs (`/docs`) showcasing a real backend.

---

## Project 9 — ETL Pipeline
**Phase:** 3 | **Difficulty:** ⭐⭐⭐⭐ Hard | **Time:** 15–20 h

**Features**
- Extract: public API (e.g., exchange rates, COVID, weather)
- Transform: clean + enrich with Pandas (dedupe, normalize, joins)
- Load: Postgres via SQLAlchemy (upserts)
- Scheduled: `APScheduler` or `cron`
- Dashboard output as Markdown + CSV
- Tests for each stage (unit + integration)
- Structured logging + `--dry-run` mode

**Tools:** `pandas`, `requests`, `SQLAlchemy`, `APScheduler`, `pytest`.
**Skills gained:** Full data engineering loop + scheduled jobs.
**Expected outcome:** A scheduled pipeline with observability and tests.

---

## Project 10 — Automation Bot (choose one)
**Phase:** 3 | **Difficulty:** ⭐⭐⭐⭐ Hard | **Time:** 15–20 h

Pick one that solves a real pain you have.

**Option A — Portfolio tracker**
- Pulls stock / crypto prices daily, emails you a PDF summary.

**Option B — Job applications helper**
- Scrapes job boards for keywords, de-duplicates, emails you a curated list.

**Option C — File cleaner**
- Watches your `Downloads` folder, sorts by file type, archives old files.

**Tools:** `requests`, `selenium` or `playwright`, `smtplib`, `schedule`, `pathlib`.
**Skills gained:** Automation end-to-end — scraping, parsing, notifications, scheduling.
**Expected outcome:** A bot that replaces a recurring manual task in your life.

---

# Portfolio Capstones (3–5 of these for a senior-ready CV)

These are the projects you'll talk about in interviews. Pick 2 minimum; aim for 3–5 spread over Phase 4 + the months after.

---

## Capstone A — SaaS Starter Kit
**Difficulty:** ⭐⭐⭐⭐⭐ Expert | **Time:** 80–120 h

**Features**
- Auth (email/password + OAuth with Google)
- Multi-tenant data model
- Subscription billing via **Stripe** (plans, trials, webhooks, invoices)
- Admin dashboard (users, orgs, feature flags)
- Rate limiting + audit log
- Transactional emails (welcome, reset password) via Postmark/Resend
- Observability: structured logs + Prometheus + Sentry
- React / HTMX frontend
- CI/CD + deployed live with custom domain + HTTPS

**Tools:** FastAPI, Postgres, Redis, Celery, Stripe, Docker, Terraform (optional), React or HTMX.
**Expected outcome:** A launch-ready SaaS skeleton. Open source it — this is gold on a resume.

---

## Capstone B — Real-time Data Platform
**Difficulty:** ⭐⭐⭐⭐⭐ Expert | **Time:** 60–100 h

**Features**
- Ingest streaming data (Kafka / Redpanda / NATS)
- Python consumers compute rolling windows, anomalies
- Store in Postgres + TimescaleDB
- Grafana dashboards + alerting
- Backfill job for historical data
- Health checks + Prometheus metrics

**Tools:** Kafka or Redpanda, `aiokafka`, `asyncio`, SQLAlchemy, TimescaleDB, Grafana, Prometheus.
**Expected outcome:** A streaming pipeline — highly marketable for data roles.

---

## Capstone C — End-to-end ML Product
**Difficulty:** ⭐⭐⭐⭐⭐ Expert | **Time:** 80–120 h

**Features**
- Train a real model (recommendation, classification, NLP, vision — your choice)
- Experiment tracking with **MLflow**
- Data & feature versioning (**DVC** or feature store)
- FastAPI inference service (Dockerized)
- A simple frontend to try predictions
- CI trains + validates on PR; deploys on merge
- Monitoring: prediction drift, latency, error rates

**Tools:** PyTorch or Scikit-learn, FastAPI, MLflow, DVC, Docker, GitHub Actions.
**Expected outcome:** Demonstrates you can ship ML, not just run notebooks.

---

## Capstone D — Open-Source CLI / Library
**Difficulty:** ⭐⭐⭐⭐ Hard | **Time:** 40–80 h

**Features**
- Solves a real pain (e.g., a better `grep`, a `kubectl` plugin, a small linter)
- Clean public API with type hints
- Published to PyPI via CI
- Docs on Read the Docs or MkDocs
- Clear contribution guide, issue templates, PR templates
- > 80% test coverage
- Semantic versioning + changelog

**Tools:** `typer` or `click`, `rich`, `pyproject.toml`, MkDocs.
**Expected outcome:** Downloads + stars = proof you can deliver public software.

---

## Capstone E — Automation / RPA Platform
**Difficulty:** ⭐⭐⭐⭐ Hard | **Time:** 60–100 h

**Features**
- Orchestrator with scheduling, retries, alerting (Airflow or Prefect)
- Jobs: web scraping (Playwright), report generation, email distribution
- Small web UI to kick off runs and see logs
- Persisted run history in Postgres
- Deployed on a VPS with systemd or a container host

**Tools:** Airflow or Prefect, Playwright, FastAPI, Postgres, Docker.
**Expected outcome:** A platform that demonstrably replaces manual corporate toil.

---

## Project rubric — self-assessment

For every project, score yourself 1–5 on:

- [ ] **Code quality** — readable, typed, linted, idiomatic
- [ ] **Tests** — meaningful, not just coverage theater
- [ ] **Documentation** — README explains *why* and *how*
- [ ] **Operability** — easy to install; errors are logged
- [ ] **Deployment** — lives on a public URL (where applicable)
- [ ] **Completeness** — fulfills all listed features
- [ ] **Extensibility** — a new feature would be easy to add

Goal by end of Phase 4: every capstone scores **4+ on every dimension**.

---

## Publishing strategy

Each project gets:

1. **A public GitHub repo** with a clean history.
2. **A README** with: screenshot/GIF, badges, install, usage, design notes, license.
3. **A live URL** (if applicable).
4. **A short blog post** (your own site, dev.to, Medium, or LinkedIn) — "What I built and what I learned."
5. **A mention** on your CV and LinkedIn projects section.

This turns 6 months of study into a hireable portfolio.
