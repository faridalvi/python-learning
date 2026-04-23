# Specialization Tracks

> After Phase 3 (end of Week 18) you should pick **one** track to go deep on for Phase 4 and beyond. Each track below is a **12-week plan** layered on top of the roadmap.

**Decision matrix**

| You like… | Pick |
|-----------|------|
| Building products users click on | **Web Development** |
| Digging into data, making sense of reality | **Data Science** |
| Training models, ML/AI research | **Machine Learning / AI** |
| Making repetitive tasks disappear | **Automation / Scripting** |

Can't decide? Try 1 week of each (a half-day workshop, one mini-project). Whichever felt addictive — follow that one.

---

## Track 1 — Web Development

**Goal:** Ship production web applications (backend + basic frontend) at a mid-to-senior level.

### Core stack
- **Backend:** FastAPI (modern) or Django + DRF (batteries-included)
- **Database:** PostgreSQL (+ Alembic migrations)
- **Cache / queue broker:** Redis
- **Async jobs:** Celery (or `rq`, Arq)
- **Frontend:** HTMX (simple) or React/Next.js (interactive) or Vue
- **Deployment:** Docker, nginx/Caddy, Fly.io / Render / AWS ECS
- **Observability:** Sentry, structured logging, Prometheus/Grafana

### 12-week plan
| Week | Focus |
|------|-------|
| 1 | Deep-dive one framework (FastAPI OR Django). Build a CRUD app with tests. |
| 2 | Auth: JWT, OAuth, password hashing, refresh tokens. |
| 3 | Database design: normalization, indexes, constraints, Alembic. |
| 4 | N+1 queries, `select_related`/`prefetch_related`, eager loading. Query profiling. |
| 5 | Caching strategies: Redis, cache invalidation, rate limiting. |
| 6 | Background jobs with Celery. Scheduled tasks. Idempotency. |
| 7 | REST best practices, versioning, pagination, filtering, HATEOAS basics. |
| 8 | WebSockets + Server-Sent Events (real-time). |
| 9 | Security: CSRF, CORS, XSS, SQLi, rate limiting, secret management, OWASP Top 10. |
| 10 | Testing: unit + integration + e2e (Playwright). Test fixtures, factories. |
| 11 | Deployment: Docker, CI/CD, zero-downtime deploys, feature flags. |
| 12 | Observability: logs (structlog), metrics (Prometheus), tracing (OTel), alerts. |

### Exercises
1. Refactor your Phase 3 API to use a proper service layer (repository + service pattern).
2. Add Redis caching + cache invalidation on writes.
3. Add a Celery worker that generates and emails a weekly PDF report.
4. Add WebSocket chat.
5. Write 50 tests total, including 10 e2e with Playwright.
6. Deploy to a public URL with HTTPS and CI/CD.

### Recommended reading
- *Two Scoops of Django* — Greenfeld & Roy
- *Architecture Patterns with Python* — Percival & Gregory
- *Designing Web APIs* — O'Reilly
- *OWASP Top 10* — 10 pages you must read

### Portfolio target (end of track)
- Capstone A (SaaS Starter) **OR** a full Django app deployed live with real users.

---

## Track 2 — Data Science

**Goal:** Clean, analyze, visualize, and communicate from real datasets. Work as an analyst or data scientist.

### Core stack
- **Analysis:** Pandas (or Polars), NumPy
- **Visualization:** Matplotlib, Seaborn, Plotly, Streamlit
- **Notebooks:** Jupyter / JupyterLab
- **Statistics:** `scipy.stats`, `statsmodels`
- **Data access:** SQL (PostgreSQL), `sqlalchemy`, `duckdb`
- **Experiment environment:** `conda` / `uv`, `nbdev`, `nbstripout`

### 12-week plan
| Week | Focus |
|------|-------|
| 1 | NumPy deep dive: broadcasting, vectorization, memory. |
| 2 | Pandas deep dive: groupby, multi-index, window functions. |
| 3 | Statistics refresher: distributions, hypothesis tests, confidence intervals. |
| 4 | Exploratory Data Analysis workflow: missingness, outliers, feature types. |
| 5 | Data cleaning patterns: de-dup, joins, type coercion, text normalization. |
| 6 | Visualization: choosing the right chart, color, annotations. |
| 7 | SQL mastery: window functions, CTEs, EXPLAIN. |
| 8 | Communicating: Jupyter → HTML/PDF reports, Streamlit dashboards. |
| 9 | Time-series analysis: resampling, seasonality, decomposition, ARIMA basics. |
| 10 | A/B test analysis + causal-inference primer. |
| 11 | Dask / Polars for bigger-than-RAM data. |
| 12 | Portfolio: end-to-end case study with a write-up. |

### Exercises
1. Take a Kaggle dataset; do a full EDA with 10 insights and 10 charts.
2. Reproduce a classic data-viz (e.g., Minard's Napoleon march) from raw data.
3. Build a Streamlit dashboard over a Postgres DB (live filters + charts).
4. Load a 5 GB CSV into DuckDB and query it with SQL; compare to Pandas.
5. Analyze a real A/B test result; write up methodology + conclusion.

### Recommended reading
- *Python for Data Analysis* (3rd ed.) — Wes McKinney (Pandas creator)
- *Storytelling with Data* — Cole Nussbaumer Knaflic
- *The Art of Statistics* — David Spiegelhalter
- *Practical Statistics for Data Scientists* — Bruce & Bruce

### Portfolio target
- 3 deep analytical case studies on GitHub + a live Streamlit dashboard.

---

## Track 3 — Machine Learning / AI

**Goal:** Go from Jupyter experiments to production ML systems.

### Core stack
- **Classical ML:** Scikit-learn, XGBoost / LightGBM
- **Deep learning:** PyTorch (primary) + Hugging Face Transformers
- **Experiment tracking:** MLflow, Weights & Biases
- **Data/feature versioning:** DVC, Feast
- **Serving:** FastAPI + ONNX Runtime / TorchServe / TF Serving
- **Orchestration:** Airflow or Prefect
- **Hardware:** GPU (local or Colab/Kaggle/cloud)

### 12-week plan
| Week | Focus |
|------|-------|
| 1 | Scikit-learn pipelines, cross-validation, metrics. |
| 2 | Feature engineering + `ColumnTransformer`. |
| 3 | Gradient boosting: XGBoost / LightGBM / CatBoost. |
| 4 | Unsupervised: k-means, PCA, UMAP, clustering evaluation. |
| 5 | PyTorch fundamentals: tensors, autograd, `nn.Module`, training loop. |
| 6 | CNNs + transfer learning on an image dataset. |
| 7 | RNNs / Transformers; fine-tune a small LLM with Hugging Face. |
| 8 | Experiment tracking: MLflow; reproducibility (seeds, data hashes). |
| 9 | MLOps 101: data pipelines, CI for models, model registry. |
| 10 | Model serving: FastAPI inference service + Docker; latency optimization. |
| 11 | Monitoring: drift, data quality, prediction distributions. |
| 12 | Capstone: end-to-end ML product (train → register → serve → monitor). |

### Exercises
1. Build a Scikit-learn pipeline + GridSearchCV on a tabular dataset.
2. Implement gradient descent from scratch (for intuition).
3. Fine-tune a Hugging Face model on a small NLP classification task.
4. Build a FastAPI inference service for your model; Dockerize; load-test.
5. Add MLflow tracking; register the model; deploy from the registry.

### Recommended reading
- *Hands-On ML with Scikit-Learn, Keras & TensorFlow* — Aurélien Géron
- *Deep Learning with PyTorch* — Eli Stevens et al.
- *Designing Machine Learning Systems* — Chip Huyen
- *Machine Learning Engineering* — Andriy Burkov

### Portfolio target
- Capstone C (end-to-end ML product) with live inference URL + model card + drift monitoring.

---

## Track 4 — Automation / Scripting

**Goal:** Replace manual toil with reliable, scheduled, well-tested automation.

### Core stack
- **HTTP:** `requests`, `httpx`
- **Browser automation:** Playwright (primary), Selenium
- **Parsing:** `beautifulsoup4`, `lxml`, `pdfminer.six`, `openpyxl`, `pandas`
- **Scheduling:** `APScheduler`, cron, systemd timers, Windows Task Scheduler
- **Workflow orchestration:** Airflow or Prefect
- **Notifications:** email (`smtplib`), Slack / Teams webhooks
- **RPA (when needed):** `pyautogui`, `pywinauto`

### 12-week plan
| Week | Focus |
|------|-------|
| 1 | Requests + sessions + retries + pagination patterns. |
| 2 | HTML parsing with BeautifulSoup; robust selectors. |
| 3 | Playwright: navigation, forms, waits, auth, cookies. |
| 4 | File handling: CSV, Excel (`openpyxl`), PDF (`pdfminer.six` / `pypdf`). |
| 5 | Email + Slack notifications; templated messages. |
| 6 | Scheduling: cron vs APScheduler vs workflow tools. |
| 7 | Workflow orchestration: Airflow/Prefect DAGs with retries + SLAs. |
| 8 | Error handling, idempotency, deduplication. |
| 9 | Secrets management: env vars, keyring, secret stores. |
| 10 | Observability for automations: structured logs, run history DB, dashboards. |
| 11 | Desktop automation for legacy apps (`pyautogui`, `pywinauto`). |
| 12 | Capstone: automation platform with UI + history + alerting. |

### Exercises
1. Build a script that logs into a site with 2FA-email, pulls a report, saves it.
2. Build a daily job that compares today's report to yesterday's and emails the diff.
3. Re-implement Project 10 (automation bot) as an Airflow DAG with retries.
4. Monitor a price on an e-commerce site; Slack alert on drop.
5. Build a tiny web UI (`streamlit`) showing automation runs + logs.

### Recommended reading
- *Automate the Boring Stuff with Python* — Al Sweigart (required)
- Airflow docs (skim "Best Practices")
- Playwright "best practices" page

### Portfolio target
- Capstone E (automation platform) running real, scheduled, observable jobs.

---

## Cross-track fundamentals (everyone)

Regardless of track, keep these sharp:

- **Git + GitHub.** Branching, rebasing, PR reviews.
- **SQL.** Window functions, CTEs, indexes, EXPLAIN.
- **Linux / Bash.** `ssh`, `grep`, `awk`, `find`, process management.
- **HTTP, JSON, REST.** Status codes, headers, auth schemes.
- **Docker.** Build, tag, run, compose.
- **Testing discipline.** Even for a notebook, write one assertion.
- **Documentation.** A clear README beats another feature.

---

## When should you switch tracks?

Give your chosen track **at least 3 months** before judging. Early frustration is normal. Switch only if:
- You realize a different domain is where the real problems you care about live
- The market opportunities in your chosen track do not match your career goals
- You have shipped at least one real project in the original track

Otherwise — depth compounds. Stick with it.
