# Causality · [Try Causality](https://causality-x0qi.onrender.com)

![Python](https://img.shields.io/badge/Python-Django-3776AB?style=flat-square&logo=python&logoColor=white)
![Database](https://img.shields.io/badge/Storage-SQLite%20%7C%20PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Ingestion](https://img.shields.io/badge/Ingestion-JSON%20%7C%20Jaeger-60D0E4?style=flat-square)
![Server](https://img.shields.io/badge/Server-Gunicorn%20%7C%20WhiteNoise-499848?style=flat-square)

**Causality** is a trace-comparison and investigation tool for analyzing latency regressions between a baseline execution and a degraded execution. Rather than conflating correlation with causality, it aggregates matched operation durations, evaluates execution-tree evidence, and surfaces ranked investigation candidates alongside explicit methodological limits[span_0](start_span)[span_0](end_span).

---

## Problem & Thesis

When a distributed request slows down—for instance, from `120 ms` to `310 ms` across an API gateway, service layer, and database—latency increases rarely distribute evenly across call trees[span_1](start_span)[span_1](end_span). Ranking operations solely by observed duration increase risks mistaking an upstream caller or symptom for an independent regression source[span_2](start_span)[span_2](end_span).

Causality structures investigation around a deterministic pipeline:

```text
Ingest (Pasted JSON / File Upload / Jaeger Query)
  ──▶ Structural & DAG Validation
  ──▶ Canonical Span Normalization (ns)
  ──▶ Cohort Aggregation & Operation Matching
  ──▶ Regression Ranking & Descendant Evidence
  ──▶ Evidence Reporting & ComparisonRun Persistence
```

---

## Analytical Model & Evidence

### 1. Span Normalization & Median Delta
Each span records `trace_id`, `span_id`, `parent_span_id`, `service_name`, `operation_name`, `start_time_ns`, and `end_time_ns`, with duration $D_{\text{span}} = T_{\text{end}} - T_{\text{start}}$ in nanoseconds[span_3](start_span)[span_3](end_span). Spans are grouped by `(service_name, operation_name)` and summarized by sample count and median duration[span_4](start_span)[span_4](end_span).

For operations matched across both baseline and degraded datasets, Causality computes the median shift:

$$\Delta_o = M_{\text{degraded},o} - M_{\text{baseline},o}$$

Medians resist single-span extremes better than arithmetic means, though they do not capture full distributions, percentiles, or statistical significance—and operations appearing in only one dataset are not treated as direct matched regressions without further assumptions[span_5](start_span)[span_5](end_span).

### 2. Execution-Aware Descendant Evidence
When both a parent and a descendant exhibit latency growth, Causality inspects descendant regression evidence (`descendant_regression_evidence_ns`), records whether an operation is `discounted_as_parent_symptom`, and computes `adjusted_delta_ns` alongside raw measurements[span_6](start_span)[span_6](end_span):

| Classification | Meaning in Causality |
| :--- | :--- |
| `own_regression_no_descendant_regression_observed` | Operation shows observed regression without observed descendant regression[span_7](start_span)[span_7](end_span). |
| `possible_parent_symptom` | Observed regression aligns with descendant evidence and is discounted as a candidate symptom[span_8](start_span)[span_8](end_span). |
| `mixed_parent_descendant_evidence` | Both local and descendant evidence appear in the comparison[span_9](start_span)[span_9](end_span). |
| `no_own_regression_descendant_regression_observed` | No own median regression observed, while descendant regression is present[span_10](start_span)[span_10](end_span). |
| `no_observed_regression` | No observed latency regression in the operation[span_11](start_span)[span_11](end_span). |

These classifications are execution-aware heuristics to narrow investigation, not proofs of root cause[span_12](start_span)[span_12](end_span).

---

## Architecture & Correctness Invariants

Causality separates its core analysis and evidence-reporting logic (`causality/`) from web ingestion, persistence, and rendering (`webapp/`, `templates/`, `config/`)[span_13](start_span)[span_13](end_span):

```text
causality/
├── causality/          # trace_analysis.py, evidence_reporting.py
├── webapp/             # models.py (ComparisonRun), views.py, jaeger_client.py, urls.py, migrations/
├── config/             # settings.py, urls.py, wsgi.py, asgi.py
├── templates/causality/# compare.html (dark Spectrum UI)
└── tests/              # Web workflow, persistence, limits, evidence reporting, trace ingestion
```

* **Validation & Acyclicity:** Enforces unique trace IDs, unique span IDs per trace, non-empty service and operation names, integer (non-boolean) timestamps, $T_{\text{end}} \ge T_{\text{start}}$, valid parent span references, and cycle-free parent relationships before analysis[span_14](start_span)[span_14](end_span).
* **Bounded Ingestion:** Enforces a **1 MiB** limit per normalized JSON dataset, **3 MiB** multipart request body limit, and Jaeger query bounds of **1–100 traces**, **8 MiB** response size, and an **8-second** timeout[span_15](start_span)[span_15](end_span).
* **Measurement Preservation & Persistence:** Retains raw baseline/degraded medians and deltas alongside heuristic fields, saving valid runs via Django ORM (`ComparisonRun`) using SQLite locally or PostgreSQL via `DATABASE_URL`[span_16](start_span)[span_16](end_span).

---

## Boundaries & Limitations

Causality is an investigation aid rather than a tracing backend, profiler, causal-inference engine, or automated root-cause oracle[span_17](start_span)[span_17](end_span). Concurrency/parallelism, missing spans, workload or naming shifts, small/untested sample distributions, network reachability of `JAEGER_QUERY_URL` (where `localhost` on Render refers to the container, not your local machine), and lack of per-user authentication on persisted trace data all bound how results should be interpreted[span_18](start_span)[span_18](end_span).

---

## Setup, Verification & Deployment

### Local Development
```powershell
git clone [https://github.com/harishwaranvijayakumar-code/causality.git](https://github.com/harishwaranvijayakumar-code/causality.git)
cd causality
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
python manage.py migrate
python manage.py runserver
```

### Checks & Tests
```powershell
python manage.py check
python manage.py check --deploy
python manage.py makemigrations --check --dry-run
python -m pip check
python manage.py collectstatic --noinput
python -m pytest -q
```

### Deployment (Render)
Served via Gunicorn and WhiteNoise with PostgreSQL persistence (`DATABASE_URL`)[span_19](start_span)[span_19](end_span):

* **Build:** `pip install -r requirements.txt && python manage.py collectstatic --noinput`[span_20](start_span)[span_20](end_span)
* **Start:** `python manage.py migrate && gunicorn config.wsgi:application`[span_21](start_span)[span_21](end_span)

| Variable | Purpose |
| :--- | :--- |
| `SECRET_KEY` | Django production secret |
| `DEBUG` | Set to `False` in production |
| `ALLOWED_HOSTS` | Allowed hostnames |
| `DATABASE_URL` | PostgreSQL connection URL |
| `JAEGER_QUERY_URL` | Reachable Jaeger Query base URL |
| `SECURE_HSTS_SECONDS` | HSTS duration after HTTPS verification |[span_22](start_span)[span_22](end_span)
