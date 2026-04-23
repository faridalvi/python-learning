# Phase 4 — Expert (Weeks 19–24)

> **Goal:** Design systems. Ship production software. Choose and own a specialization.

**Duration:** ~6 weeks | **Time budget:** ~120 hours (~20 h/week) | **Prerequisite:** Phase 3 complete

---

## Table of contents

1. [Metaclasses and the descriptor protocol](#1-metaclasses-and-the-descriptor-protocol)
2. [`__slots__` and memory optimization](#2-__slots__-and-memory-optimization)
3. [Abstract base classes and protocols](#3-abstract-base-classes-and-protocols)
4. [Design patterns in Python](#4-design-patterns-in-python)
5. [Packaging and distribution](#5-packaging-and-distribution)
6. [CI/CD with GitHub Actions](#6-cicd-with-github-actions)
7. [Docker and containers](#7-docker-and-containers)
8. [Cloud deployment](#8-cloud-deployment)
9. [Python ↔ C: extensions and FFI](#9-python--c-extensions-and-ffi)
10. [Architecture: patterns that scale](#10-architecture-patterns-that-scale)
11. [Observability](#11-observability)
12. [Choosing a specialization](#12-choosing-a-specialization)
13. [Portfolio capstone projects](#portfolio-capstones)
14. [Common mistakes](#common-expert-mistakes)
15. [Phase 4 checklist](#phase-4-checklist)

---

## 1. Metaclasses and the descriptor protocol

### Classes *are* objects
Every class in Python is an instance of a **metaclass** (default: `type`).

```python
class Foo: pass

type(Foo)      # <class 'type'>
Foo.__class__  # <class 'type'>
```

You can create classes at runtime with `type(name, bases, namespace)`:
```python
Foo = type("Foo", (), {"x": 10, "greet": lambda self: "hi"})
Foo().greet()   # 'hi'
```

### Custom metaclass
```python
class UppercaseMeta(type):
    def __new__(mcs, name, bases, ns):
        ns = {
            k.upper() if not k.startswith("__") else k: v
            for k, v in ns.items()
        }
        return super().__new__(mcs, name, bases, ns)

class Foo(metaclass=UppercaseMeta):
    def greet(self): return "hi"

Foo.GREET      # Exists
# Foo.greet    # AttributeError
```

**When to use metaclasses:** rarely. ORM frameworks (Django, SQLAlchemy), plugin registries, API definitions (GraphQL libs). Before reaching for a metaclass, try `__init_subclass__` or a class decorator — they handle 95% of cases.

### Descriptors
Descriptors are objects that implement `__get__` / `__set__` / `__delete__`. They are how `@property`, `@classmethod`, and `@staticmethod` work under the hood.

```python
class Positive:
    def __set_name__(self, owner, name):
        self._name = "_" + name
    def __get__(self, instance, owner):
        return getattr(instance, self._name)
    def __set__(self, instance, value):
        if value <= 0: raise ValueError("must be positive")
        setattr(instance, self._name, value)

class Account:
    balance = Positive()
    def __init__(self, b): self.balance = b

Account(100)          # ok
Account(-1)           # ValueError
```

---

## 2. `__slots__` and memory optimization

By default each instance has a `__dict__` — flexible but costs memory.
`__slots__` restricts attributes and saves memory/time.

```python
class Point:
    __slots__ = ("x", "y")
    def __init__(self, x, y):
        self.x, self.y = x, y

p = Point(1, 2)
# p.z = 3              # AttributeError
```

**Use when:** you create millions of instances (game engines, sensor data). Otherwise unnecessary.

Also avoid `__dict__` bloat by using `@dataclass(slots=True)` (Python 3.10+).

---

## 3. Abstract base classes and protocols

### `abc` — nominal (is-a) typing
```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self) -> float: ...

class Circle(Shape):
    def __init__(self, r): self.r = r
    def area(self): return 3.14159 * self.r ** 2

# Shape()  # TypeError — can't instantiate abstract
```

### `typing.Protocol` — structural (duck) typing
```python
from typing import Protocol

class SupportsArea(Protocol):
    def area(self) -> float: ...

def total_area(shapes: list[SupportsArea]) -> float:
    return sum(s.area() for s in shapes)
```

Anything with an `area()` method satisfies `SupportsArea` — no inheritance required. This is the Pythonic equivalent of a Go interface.

---

## 4. Design patterns in Python

Patterns *feel* different in Python — the language already solves many classic problems (first-class functions, dynamic typing, default arguments).

### Singleton
```python
def singleton(cls):
    inst = {}
    def get(*a, **kw):
        if cls not in inst: inst[cls] = cls(*a, **kw)
        return inst[cls]
    return get

@singleton
class Config: ...
```

Or just use a module — modules are singletons in Python.

### Factory
```python
class Shape:
    @classmethod
    def create(cls, kind, **kwargs):
        return {"circle": Circle, "square": Square}[kind](**kwargs)
```

### Strategy — first-class functions make this trivial
```python
def sort_users(users, *, key):
    return sorted(users, key=key)

sort_users(users, key=lambda u: u.name)
sort_users(users, key=lambda u: u.created_at)
```

### Observer / pub-sub
```python
from collections import defaultdict

class EventBus:
    def __init__(self): self._subs = defaultdict(list)
    def on(self, event, fn): self._subs[event].append(fn)
    def emit(self, event, *a, **kw):
        for fn in self._subs[event]:
            fn(*a, **kw)
```

### Adapter / Facade / Decorator
- Adapter: a thin wrapper class exposing a different API.
- Facade: a module that hides a complex subsystem.
- Decorator: literally Python decorators (`@foo`).

Read *Architecture Patterns with Python* (Percival/Gregory) for the full picture — Repository, Unit of Work, CQRS, Event-driven.

---

## 5. Packaging and distribution

### `pyproject.toml` — the modern standard
```toml
[build-system]
requires = ["setuptools>=68", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "my-awesome-tool"
version = "0.1.0"
description = "..."
authors = [{name = "Your Name", email = "you@x.com"}]
readme = "README.md"
requires-python = ">=3.10"
dependencies = [
    "requests>=2.31",
    "rich>=13",
]

[project.optional-dependencies]
dev = ["pytest>=7", "mypy", "ruff"]

[project.scripts]
my-tool = "my_tool.cli:main"
```

### Build & publish
```bash
pip install build twine
python -m build                    # creates dist/*.whl and *.tar.gz
twine upload dist/*                # publish to PyPI
```

### Poetry — alternative with better UX
```bash
poetry init
poetry add requests
poetry add --group dev pytest
poetry build
poetry publish
```

### `uv` — fastest option (Astral)
```bash
uv init
uv add requests
uv sync
```

### Writing a good README
- What it does (one sentence)
- Install + quickstart
- Features
- Links: docs, examples, contributing, license
- Badges: build status, coverage, PyPI version

---

## 6. CI/CD with GitHub Actions

`.github/workflows/ci.yml`:
```yaml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.10", "3.11", "3.12"]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
      - run: pip install -e ".[dev]"
      - run: ruff check .
      - run: mypy src
      - run: pytest --cov=src --cov-report=xml
      - uses: codecov/codecov-action@v4
```

Expand with release workflows (tag push → build → publish to PyPI), Docker builds, deploy steps.

---

## 7. Docker and containers

### Dockerfile (multi-stage, small image)
```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.12-slim AS builder
WORKDIR /app
COPY pyproject.toml ./
RUN pip install --no-cache-dir --prefix=/install .

FROM python:3.12-slim
WORKDIR /app
COPY --from=builder /install /usr/local
COPY src/ ./src/
ENV PYTHONUNBUFFERED=1
EXPOSE 8000
CMD ["python", "-m", "src.main"]
```

### docker-compose.yml
```yaml
services:
  api:
    build: .
    ports: ["8000:8000"]
    env_file: .env
    depends_on: [db, redis]
  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: secret
    volumes: [pgdata:/var/lib/postgresql/data]
  redis:
    image: redis:7-alpine

volumes: {pgdata: {}}
```

### Rules
- One process per container.
- Keep images small — use `-slim` or `-alpine`, multi-stage builds.
- Never bake secrets into images — use env vars or secret mounts.
- Pin base image tags (`python:3.12.3-slim`), not `latest`.

---

## 8. Cloud deployment

### Simplest: a VPS (DigitalOcean, Hetzner)
1. Spin up Ubuntu droplet.
2. `docker compose up -d`.
3. Nginx reverse proxy + Let's Encrypt via Caddy or certbot.

### Managed: AWS / GCP / Azure
- **AWS:** ECS Fargate (container) + RDS (Postgres) + ALB + Route53.
- **GCP:** Cloud Run (container) + Cloud SQL.
- **Azure:** Container Apps + Azure DB.

### Serverless functions: AWS Lambda
```python
def handler(event, context):
    return {"statusCode": 200, "body": "Hello"}
```
Use `Mangum` to wrap ASGI apps (FastAPI) for Lambda.

### Kubernetes — when you must
- Start with the managed flavor (EKS, GKE, AKS) — never roll your own control plane for learning.
- You need this only at 10+ services or heavy scale. A `docker-compose` file on a single VPS serves most apps just fine.

---

## 9. Python ↔ C: extensions and FFI

### `ctypes` — call existing C libraries
```python
import ctypes
lib = ctypes.CDLL("libm.so.6")
lib.sqrt.argtypes = [ctypes.c_double]
lib.sqrt.restype = ctypes.c_double
lib.sqrt(16.0)
```

### `cffi` — nicer API, same purpose.

### Cython — write Python that compiles to C
```python
# mymod.pyx
def sum_squares(int n):
    cdef int i, total = 0
    for i in range(n):
        total += i * i
    return total
```
Orders of magnitude faster for tight loops.

### PyO3 (Rust) — modern high-performance extensions
Used by `polars`, `ruff`, `uv`. Worth exploring once comfortable with Python.

### Numba — JIT decorator for numeric code
```python
from numba import njit
@njit
def sum_squares(n):
    total = 0
    for i in range(n): total += i*i
    return total
```

---

## 10. Architecture: patterns that scale

### Clean layering
```
api/        — HTTP handlers (thin)
services/   — business logic (pure, testable)
domain/     — entities, value objects
adapters/   — DB, external APIs, queue
config/     — settings, env vars
tests/
```

Domain does not depend on adapters — adapters depend on domain (Dependency Inversion).

### Key patterns
- **Repository pattern** — hide DB behind an interface. Enables swapping and testing.
- **Unit of Work** — commit a set of changes atomically.
- **Event-driven** — services publish events; others subscribe. Decoupled, but harder to debug.
- **CQRS** — separate reads from writes when scale demands.
- **Dependency Injection** — pass dependencies in, don't `import` them inside functions. Pytest becomes trivial.

### Monolith vs microservices
Start with a **modular monolith**. Split into services only when teams, scaling, or failure isolation demand it. Microservices impose network latency, eventual consistency, and ops complexity — pay that price only when you must.

### Async messaging
- **Celery + Redis/RabbitMQ** — Python task queue, battle-tested.
- **Kafka** — event streaming at scale.
- **Cloud pub/sub** — SQS, PubSub, Event Grid.

---

## 11. Observability

The three pillars: **logs, metrics, traces**.

### Structured logging
```python
import structlog
log = structlog.get_logger()
log.info("user.login", user_id=42, ip="1.2.3.4")
# {"event": "user.login", "user_id": 42, "ip": "1.2.3.4", "timestamp": ...}
```

### Metrics — Prometheus
```python
from prometheus_client import Counter, Histogram

REQS = Counter("http_requests_total", "Total", ["route", "status"])
LATENCY = Histogram("http_request_seconds", "Latency", ["route"])

with LATENCY.labels("/users").time():
    ...
REQS.labels("/users", "200").inc()
```

### Tracing — OpenTelemetry
```python
from opentelemetry import trace
tracer = trace.get_tracer(__name__)

with tracer.start_as_current_span("load_user") as span:
    span.set_attribute("user.id", user_id)
    user = repo.get(user_id)
```

### Health checks
- `/healthz` — is the process up?
- `/readyz` — am I ready to serve traffic (DB reachable, migrations done)?

---

## 12. Choosing a specialization

See [`08_specialization_tracks.md`](08_specialization_tracks.md) for the full plan. At a glance:

| Track | Who it's for | Core stack |
|-------|--------------|------------|
| **Web** | You want to build products | Django/DRF, FastAPI, PostgreSQL, Redis, Celery, React/HTMX |
| **Data Science** | You love numbers and stats | Pandas, NumPy, Matplotlib, Jupyter, statsmodels, SQL |
| **ML / AI** | You want to train models | Scikit-learn, PyTorch, TensorFlow, MLflow, Ray |
| **Automation** | You love making boring things fast | Selenium, Playwright, Airflow, `schedule`, APIs |

**Pick ONE** for the next 6 weeks. Go deep. You can always add a second later.

---

## Portfolio capstones

Pick **2 of 5** — or build all 5 over the following months.

### Capstone A — Production-Grade SaaS Starter
**Stack:** FastAPI, Postgres, Redis, Celery, Docker, GitHub Actions, Stripe, React or HTMX.
**Features:** Auth (email + OAuth), multi-tenant, rate limiting, billing, admin dashboard, observability, CI/CD, deployed live.
**Outcome:** You can ship a real business.

---

### Capstone B — Real-time Data Pipeline
**Stack:** Kafka or Redpanda, Python consumers, Postgres + TimescaleDB, Grafana.
**Features:** Ingests a streaming data source, aggregates on rolling windows, dashboards, alerting.
**Outcome:** You can build streaming systems.

---

### Capstone C — ML Product
**Stack:** PyTorch/Scikit-learn, FastAPI inference server, MLflow, Docker, a simple frontend.
**Features:** Train, version, serve, and monitor a model. A/B test predictions.
**Outcome:** You can go from Jupyter to deployed model.

---

### Capstone D — Open-Source CLI Tool
**Stack:** Typer or Click, Rich, packaging via `pyproject.toml`, tests, docs on Read the Docs, PyPI publication.
**Features:** Solves a real pain you have. 100+ GitHub stars is a great goal.
**Outcome:** You ship public software with users.

---

### Capstone E — Automation Platform
**Stack:** Airflow or Prefect, Selenium/Playwright, Postgres, scheduled DAGs, a small web UI.
**Features:** Orchestrates real automations (scraping, reporting, RPA) on a schedule with retries + alerting.
**Outcome:** You can replace manual corporate work.

---

## Common expert mistakes

| Mistake | Fix |
|---------|-----|
| Reaching for microservices too early | Start with a well-modularized monolith |
| Over-abstracting for "future flexibility" | YAGNI — you aren't going to need it |
| Building metaclasses for simple problems | Use `__init_subclass__` or a class decorator |
| Hand-rolled auth / JWT / crypto | Use vetted libraries: `authlib`, `passlib`, `cryptography` |
| Mixing business logic with DB / HTTP | Keep the core pure; push I/O to adapters |
| No observability until something breaks | Add logging + metrics from day one |
| Secrets in code or Dockerfile | Env vars, secret managers (AWS SSM, Vault, Doppler) |
| `latest` tag on Docker base images | Pin exact versions; update deliberately |
| No health checks | `/healthz` + `/readyz` from the first deploy |
| Ignoring DB migrations | Alembic from day one, even for solo projects |

---

## Resources

**Books:**
- *Architecture Patterns with Python* — Percival & Gregory
- *Designing Data-Intensive Applications* — Martin Kleppmann (required reading)
- *Python Distilled* — David Beazley
- *Clean Architecture* — Robert C. Martin

**Talks (YouTube):**
- Raymond Hettinger — *"Beyond PEP 8"*, *"Transforming Code into Beautiful, Idiomatic Python"*
- David Beazley — anything on generators, async, GIL
- Brandon Rhodes — *"The Clean Architecture in Python"*

**Infrastructure:**
- *The Twelve-Factor App* — <https://12factor.net/>
- *Google SRE Book* — free online
- *Kubernetes Up & Running*

---

## Phase 4 checklist

**Knowledge**
- [ ] I can explain when (and when not) to use a metaclass.
- [ ] I can write a descriptor that validates attribute values.
- [ ] I can describe Repository, Unit of Work, and Dependency Injection patterns.
- [ ] I understand the tradeoffs of monolith vs microservices.
- [ ] I know the three pillars of observability.
- [ ] I can describe CAP theorem tradeoffs at a high level.

**Skills**
- [ ] I can set up a full `pyproject.toml` and publish a package to TestPyPI.
- [ ] I can write a GitHub Actions workflow that lints, tests, and deploys.
- [ ] I can write a minimal Dockerfile and compose file.
- [ ] I can deploy a containerized service to a real cloud provider.
- [ ] I can add structured logs + Prometheus metrics to a service.
- [ ] I can write a Celery worker with Redis as the broker.

**Portfolio**
- [ ] At least 2 capstone projects deployed with public URLs.
- [ ] At least 1 package published on PyPI (even if simple).
- [ ] At least 2 meaningful open-source contributions merged.
- [ ] LinkedIn + personal site updated with all projects.
- [ ] A CV ready for senior-level Python positions.

➡ Continue with [`08_specialization_tracks.md`](08_specialization_tracks.md) to deepen your chosen track, and [`09_interview_preparation.md`](09_interview_preparation.md) to prepare for hiring processes.
