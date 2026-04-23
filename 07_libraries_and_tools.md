# Libraries & Tools — Practical Reference

> The libraries listed in the brief, each with: **why it exists**, **minimal install**, **first-5-minutes code**, **realistic example**, and **what to learn next**.

---

## Table of contents

1. [NumPy](#1-numpy)
2. [Pandas](#2-pandas)
3. [Matplotlib](#3-matplotlib) (+ Seaborn, Plotly)
4. [Flask](#4-flask)
5. [Django](#5-django)
6. [FastAPI](#6-fastapi) *(bonus — the modern choice)*
7. [Selenium](#7-selenium) (+ Playwright)
8. [Scikit-learn](#8-scikit-learn)
9. [TensorFlow](#9-tensorflow) (+ PyTorch)
10. [Developer toolchain](#10-developer-toolchain-ruff-black-mypy-pre-commit)

---

## 1. NumPy

**Why it exists.** Fast, memory-efficient N-dimensional arrays and vectorized math — the foundation of every scientific / ML library.

**Install**
```bash
pip install numpy
```

**First 5 minutes**
```python
import numpy as np

a = np.array([1, 2, 3, 4])
b = np.arange(10)          # 0..9
c = np.zeros((3, 4))       # 3x4 zeros
d = np.random.randn(5)     # 5 normal samples

a + 10                     # vectorized
a * 2
a.sum(), a.mean(), a.std()
a[a > 2]                   # boolean indexing

m = np.array([[1, 2], [3, 4]])
m.shape, m.T, m @ m        # transpose, matmul
```

**Realistic example — vectorize a calculation**
```python
# Slow Python loop
import math
def distances(points):
    return [math.sqrt(x**2 + y**2) for x, y in points]

# Fast NumPy — 50–200× faster
pts = np.random.rand(1_000_000, 2)
dist = np.sqrt(pts[:, 0]**2 + pts[:, 1]**2)
```

**What to learn next**
- Broadcasting rules (critical — read the docs carefully).
- `np.where`, `np.select`, `np.einsum`.
- Memory layouts: C-order vs F-order, `view` vs `copy`.
- `numpy.random.Generator` (modern API).

---

## 2. Pandas

**Why it exists.** Tabular data analysis — the "Excel for Python" but programmable and 1000× more powerful.

**Install**
```bash
pip install pandas pyarrow
```

**First 5 minutes**
```python
import pandas as pd

df = pd.read_csv("sales.csv")
df.head()
df.info()
df.describe()
df.columns
df.shape

df["revenue"] = df["price"] * df["quantity"]
df.sort_values("revenue", ascending=False).head(10)

# Filter
df[df["region"] == "EU"]
df.query("price > 50 and region == 'EU'")

# Group
df.groupby("region")["revenue"].sum().sort_values(ascending=False)

# Pivot
df.pivot_table(index="region", columns="month", values="revenue", aggfunc="sum")

# Merge
customers = pd.read_csv("customers.csv")
joined = df.merge(customers, on="customer_id", how="left")

df.to_parquet("sales.parquet")   # fast columnar format
```

**Realistic example — monthly revenue per region**
```python
df["date"] = pd.to_datetime(df["date"])
monthly = (df
    .assign(month=df["date"].dt.to_period("M"))
    .groupby(["region", "month"])["revenue"]
    .sum()
    .unstack(fill_value=0)
)
monthly.plot(kind="bar", figsize=(12, 5))
```

**What to learn next**
- `groupby` + `.agg()` with multiple functions.
- Window functions: `.rolling()`, `.expanding()`.
- `apply` vs vectorized operations — prefer vectorized.
- Time-series: `resample`, `asfreq`.
- For big data: **Polars** (faster, immutable API) or **Dask** (distributed).

---

## 3. Matplotlib

**Why it exists.** Low-level, flexible plotting. Seaborn and Plotly build on top.

**Install**
```bash
pip install matplotlib seaborn plotly
```

**First 5 minutes — Matplotlib**
```python
import matplotlib.pyplot as plt
import numpy as np

x = np.linspace(0, 10, 100)
y = np.sin(x)

fig, ax = plt.subplots(figsize=(8, 4))
ax.plot(x, y, label="sin(x)")
ax.set_xlabel("x")
ax.set_ylabel("sin(x)")
ax.set_title("Sine wave")
ax.grid(True)
ax.legend()
plt.tight_layout()
plt.savefig("sine.png", dpi=150)
plt.show()
```

**Seaborn — prettier statistical plots**
```python
import seaborn as sns
tips = sns.load_dataset("tips")
sns.boxplot(data=tips, x="day", y="total_bill", hue="sex")
```

**Plotly — interactive**
```python
import plotly.express as px
fig = px.scatter(tips, x="total_bill", y="tip", color="smoker", size="size")
fig.show()
```

**What to learn next**
- Subplots + layouts (`plt.subplots(2, 2)`).
- Dashboards: **Dash** (Plotly) or **Streamlit** (the easy one).
- Color choices and accessibility (colorbrewer palettes).

---

## 4. Flask

**Why it exists.** A micro web framework. Minimal, explicit, no magic — great for small APIs and learning.

**Install**
```bash
pip install flask
```

**First app**
```python
from flask import Flask, request, jsonify

app = Flask(__name__)
TASKS = []

@app.get("/tasks")
def list_tasks():
    return jsonify(TASKS)

@app.post("/tasks")
def create_task():
    data = request.get_json()
    task = {"id": len(TASKS) + 1, "title": data["title"], "done": False}
    TASKS.append(task)
    return task, 201

if __name__ == "__main__":
    app.run(debug=True)
```

```bash
flask --app app run --debug
curl -X POST localhost:5000/tasks -H "Content-Type: application/json" -d '{"title":"buy milk"}'
```

**What to learn next**
- Blueprints for modular apps.
- `Flask-SQLAlchemy`, `Flask-Login`, `Flask-Smorest` (OpenAPI).
- Production server (`gunicorn` / `uwsgi`) — never use `flask run` in prod.

---

## 5. Django

**Why it exists.** "Batteries included" full-stack framework: ORM, admin, auth, migrations, templating. Great for content-heavy and complex apps.

**Install**
```bash
pip install django
django-admin startproject mysite
cd mysite
python manage.py startapp blog
```

**Minimal model + view**
```python
# blog/models.py
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200)
    body = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)

# blog/views.py
from django.http import JsonResponse
from .models import Post

def list_posts(request):
    return JsonResponse({
        "posts": [
            {"id": p.id, "title": p.title} for p in Post.objects.all()
        ]
    })

# blog/urls.py
from django.urls import path
from .views import list_posts
urlpatterns = [path("posts/", list_posts)]
```

```bash
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
# Admin at /admin with free CRUD for every model
```

**What to learn next**
- **Django REST Framework (DRF)** for serious APIs.
- Signals, managers, model `Meta`.
- `select_related` / `prefetch_related` — avoid N+1 queries.
- Caching (Redis), sessions, middleware.
- Celery integration for async tasks.

---

## 6. FastAPI *(bonus — modern recommendation for new APIs)*

**Why it exists.** Async, fast, type-hint driven. Auto OpenAPI + docs UI. If starting a new API today, pick this over Flask.

**Install**
```bash
pip install fastapi uvicorn[standard]
```

**Minimal API**
```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class Task(BaseModel):
    title: str
    done: bool = False

TASKS: list[Task] = []

@app.get("/tasks")
def list_tasks() -> list[Task]:
    return TASKS

@app.post("/tasks", status_code=201)
def create(task: Task) -> Task:
    TASKS.append(task)
    return task
```

```bash
uvicorn app:app --reload
# Open http://127.0.0.1:8000/docs — auto-generated Swagger UI
```

**What to learn next**
- Dependency injection (`Depends`).
- Async routes + background tasks.
- Auth (OAuth2 + JWT via `fastapi-security`).
- Pagination, filtering helpers.

---

## 7. Selenium

**Why it exists.** Drives real browsers for end-to-end tests and automation of sites without APIs.

**Install**
```bash
pip install selenium
# ChromeDriver is bundled automatically in recent Selenium versions
```

**Minimal scrape**
```python
from selenium import webdriver
from selenium.webdriver.common.by import By

driver = webdriver.Chrome()
driver.get("https://quotes.toscrape.com/")

quotes = driver.find_elements(By.CSS_SELECTOR, ".quote .text")
for q in quotes:
    print(q.text)

driver.quit()
```

**Form + login**
```python
driver.get("https://example.com/login")
driver.find_element(By.NAME, "username").send_keys("me")
driver.find_element(By.NAME, "password").send_keys("secret")
driver.find_element(By.CSS_SELECTOR, "button[type=submit]").click()
```

**What to learn next**
- `WebDriverWait` + `expected_conditions` — **never** use `time.sleep` in real automation.
- Headless mode: `webdriver.ChromeOptions()`, `--headless=new`.
- **Playwright** — modern alternative, better API, faster, built-in auto-waiting.

### Playwright (recommended alternative)
```bash
pip install playwright && playwright install chromium
```
```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch()
    page = browser.new_page()
    page.goto("https://quotes.toscrape.com/")
    for q in page.locator(".quote .text").all():
        print(q.text_content())
    browser.close()
```

---

## 8. Scikit-learn

**Why it exists.** Classical machine learning in one consistent API: preprocessing, models, evaluation. Great start before deep learning.

**Install**
```bash
pip install scikit-learn pandas
```

**Minimal classifier**
```python
import pandas as pd
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import Pipeline
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import classification_report

X, y = load_iris(return_X_y=True, as_frame=True)
X_train, X_test, y_train, y_test = train_test_split(X, y, random_state=0, stratify=y)

pipe = Pipeline([
    ("scaler", StandardScaler()),
    ("clf",    RandomForestClassifier(n_estimators=100, random_state=0)),
])
pipe.fit(X_train, y_train)

y_pred = pipe.predict(X_test)
print(classification_report(y_test, y_pred))
```

**Realistic example — cross-validation + hyperparameter search**
```python
from sklearn.model_selection import GridSearchCV

grid = GridSearchCV(
    pipe,
    {"clf__n_estimators": [50, 100, 200], "clf__max_depth": [None, 5, 10]},
    cv=5, scoring="f1_macro", n_jobs=-1,
)
grid.fit(X_train, y_train)
print(grid.best_params_, grid.best_score_)
```

**What to learn next**
- `Pipeline` + `ColumnTransformer` (handle mixed-type data cleanly).
- Persisting models: `joblib.dump(pipe, "model.joblib")`.
- Model evaluation: confusion matrix, ROC, PR curves.
- Imbalanced data: `imbalanced-learn`.
- Explainability: SHAP, permutation importance.

---

## 9. TensorFlow / PyTorch

**Why they exist.** Deep learning — neural networks with GPU/TPU acceleration. Both are excellent; **PyTorch** dominates research; both are used in production. Pick ONE to start. Recommendation: **PyTorch** for its Pythonic API.

### TensorFlow / Keras minimal example
```bash
pip install tensorflow
```
```python
import tensorflow as tf
from tensorflow.keras import layers, models

(x_train, y_train), (x_test, y_test) = tf.keras.datasets.mnist.load_data()
x_train, x_test = x_train / 255.0, x_test / 255.0

model = models.Sequential([
    layers.Flatten(input_shape=(28, 28)),
    layers.Dense(128, activation="relu"),
    layers.Dropout(0.2),
    layers.Dense(10, activation="softmax"),
])
model.compile(optimizer="adam", loss="sparse_categorical_crossentropy", metrics=["accuracy"])
model.fit(x_train, y_train, epochs=5, validation_split=0.1)
model.evaluate(x_test, y_test)
```

### PyTorch minimal example
```bash
pip install torch torchvision
```
```python
import torch, torch.nn as nn, torch.nn.functional as F
from torch.utils.data import DataLoader
from torchvision import datasets, transforms

train = datasets.MNIST("./data", train=True, download=True,
                      transform=transforms.ToTensor())
loader = DataLoader(train, batch_size=64, shuffle=True)

class Net(nn.Module):
    def __init__(self):
        super().__init__()
        self.fc1 = nn.Linear(28*28, 128)
        self.fc2 = nn.Linear(128, 10)
    def forward(self, x):
        x = x.view(-1, 28*28)
        x = F.relu(self.fc1(x))
        return self.fc2(x)

device = "cuda" if torch.cuda.is_available() else "cpu"
net = Net().to(device)
opt = torch.optim.Adam(net.parameters(), lr=1e-3)

for epoch in range(3):
    for x, y in loader:
        x, y = x.to(device), y.to(device)
        opt.zero_grad()
        loss = F.cross_entropy(net(x), y)
        loss.backward()
        opt.step()
```

**What to learn next**
- Training loop best practices (learning-rate schedules, mixed precision).
- Transfer learning (pretrained models from `torchvision.models` / `tf.keras.applications`).
- **Hugging Face Transformers** — the standard for modern NLP / vision.
- Experiment tracking: `MLflow`, `Weights & Biases`.
- Serving: TorchServe / TensorFlow Serving / FastAPI + ONNX Runtime.

---

## 10. Developer toolchain (`ruff`, `black`, `mypy`, `pre-commit`)

**Install**
```bash
pip install ruff black mypy pre-commit
```

**`pyproject.toml` snippet**
```toml
[tool.ruff]
line-length = 100
select = ["E", "F", "I", "UP", "B", "SIM"]

[tool.black]
line-length = 100

[tool.mypy]
python_version = "3.11"
strict = true
```

**`.pre-commit-config.yaml`**
```yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.4.0
    hooks: [{id: ruff}, {id: ruff-format}]
  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.10.0
    hooks: [{id: mypy}]
```

```bash
pre-commit install   # runs on every commit
```

**Why bother?** Hundreds of bug classes caught automatically. Code reviewers focus on logic, not style.

---

## Quick cheat sheet — what to use when

| Task | Library |
|------|---------|
| Fast array math | NumPy |
| Tabular data | Pandas (or Polars for speed) |
| Plots (scripts, papers) | Matplotlib + Seaborn |
| Plots (dashboards) | Plotly + Dash / Streamlit |
| Tiny API / prototype | Flask or FastAPI |
| Full-stack web app | Django + DRF |
| Modern async API | **FastAPI** |
| Browser automation | **Playwright** > Selenium |
| HTTP client (sync) | `requests` |
| HTTP client (async / modern) | `httpx` |
| Classical ML | Scikit-learn |
| Deep learning | **PyTorch** (research); TF (production + TFLite) |
| Model serving | FastAPI + ONNX / TorchServe |
| Data pipelines (batch) | `pandas` + Airflow / Prefect |
| Data pipelines (streaming) | Kafka + `aiokafka` |
| Task queue | Celery + Redis |
| Scheduling | APScheduler / cron |
| Tests | **pytest** |
| Linting/formatting | **ruff** + black |
| Types | **mypy** |
| Packaging | **uv** or Poetry |
| CLI | **typer** (decorator-based) or click |
| Rich output | **rich** |
