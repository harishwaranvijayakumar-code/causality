# Causality · [Try Causality](https://causality-x0qi.onrender.com)

[![Tests](https://img.shields.io/badge/Tests-114%20passing-2ea44f?style=for-the-badge&logo=pytest&logoColor=white)](https://github.com/harishwaranvijayakumar-code/causality)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Backend](https://img.shields.io/badge/Backend-Django-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![Ingestion](https://img.shields.io/badge/Ingestion-Jaeger%20Query-60D0E4?style=for-the-badge&logo=jaeger&logoColor=black)](https://www.jaegertracing.io/)
[![Storage](https://img.shields.io/badge/Storage-PostgreSQL%20%7C%20SQLite-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![WSGI](https://img.shields.io/badge/Server-Gunicorn-499848?style=for-the-badge&logo=gunicorn&logoColor=white)](https://gunicorn.org/)

**Causality** is a differential distributed-trace analysis engine that isolates, quantifies, and ranks operation-level latency regressions between a baseline and a degraded execution. By pairing non-parametric span aggregation with call-graph descendant evidence, it separates primary bottleneck candidates from ancestor spans suffering transitive latency amplification.

> **Epistemic Boundary:** Causality is an investigative narrowing tool, not an automated root-cause oracle. It distinguishes measurable timing shifts from heuristic call-graph interpretations without conflating observational correlation with causal proof.

---

## 1. Problem Formulation: Ancestor Latency Amplification

In multi-tier service topologies, a localized slowdown in a leaf dependency propagates upward through synchronous call chains, inflating the wall-clock duration of every upstream ancestor:

```text
Baseline Execution                    Degraded Execution                    Observed Delta (Δ)
──────────────────                    ──────────────────                    ──────────────────
API Request        120 ms             API Request        310 ms             +190 ms (Symptom)
├── User Service    25 ms             ├── User Service    28 ms               +3 ms
├── Product Svc     35 ms             ├── Product Svc    190 ms             +155 ms (Candidate)
└── DB Query        20 ms             └── DB Query        22 ms               +2 ms
```

Ranking operations purely by raw latency delta misidentifies high-level entrypoints as independent bottlenecks. Causality addresses this through a deterministic pipeline that validates DAG structure, normalizes nanosecond intervals, computes median shifts across matched `(service_name, operation_name)` pairs, and discounts ancestor deltas attributable to regressing descendants.

---

## 2. Analytical & Mathematical Model

### Canonical Span Representation
Every ingested span is normalized into an immutable nanosecond-precision record:

$$\text{Span} = (\text{trace\_id},\; \text{span\_id},\; \text{parent\_span\_id},\; \text{service},\; \text{operation},\; t_{\text{start}},\; t_{\text{end}})$$

$$D_{\text{span}} = t_{\text{end}} - t_{\text{start}}, \quad t_{\text{end}} \ge t_{\text{start}}$$

### Operation Aggregation & Regression Delta
Spans are grouped by operation identity $o = (\text{service\_name}, \text{operation\_name})$. To suppress distortion from transient tail outliers across small trace windows, Causality computes the median duration $M$ over $n$ samples in each dataset:

$$\Delta_o = M_{\text{degraded}, o} - M_{\text{baseline}, o}$$

Operations present in only one dataset are excluded from direct delta ranking rather than imputed.

### Execution-Aware Descendant Evidence
For each matched operation $o$, the engine traverses trace parent-child edges to aggregate `descendant_regression_evidence_ns`, derive an `adjusted_delta_ns`, and assign one of five explicit evidence classifications while preserving raw medians:

| Classification | Structural Interpretation |
| :--- | :--- |
| `no_observed_regression` | $\Delta_o \le 0$; no latency degradation observed. |
| `own_regression_no_descendant_regression_observed` | Positive $\Delta_o$ with no regressing child spans; primary investigation target. |
| `possible_parent_symptom` | Positive $\Delta_o$ substantially accounted for by descendant regressions; flagged via `discounted_as_parent_symptom`. |
| `mixed_parent_descendant_evidence` | Both self-time and descendant operations exhibit measurable latency increases. |
| `no_own_regression_descendant_regression_observed` | Descendants degraded without a corresponding net median increase in the parent. |

---

## 3. System Architecture

The core analysis engine (`causality/`) is strictly decoupled from HTTP transport, template rendering, and ORM persistence (`webapp/`), enabling deterministic verification independent of web state.

```text
  ┌──────────────────────────┐
  │     Ingestion Adapters   │  Paste JSON │ File Upload (≤1 MiB) │ Jaeger Query API
  └────────────┬─────────────┘
               ▼
  ┌──────────────────────────┐
  │  Validation & Canonical  │  DAG acyclicity, unique IDs, strict int timestamps
  │      Normalization       │
  └────────────┬─────────────┘
               ▼
  ┌──────────────────────────┐
  │   Trace Analysis Core    │  Median aggregation, deterministic ranking,
  │  (trace_analysis.py)     │  descendant regression discounting
  └────────────┬─────────────┘
               ▼
  ┌──────────────────────────┐
  │   Evidence Reporting &   │  Classification tagging, raw-metric preservation,
  │   Django Persistence     │  ComparisonRun storage (SQLite / PostgreSQL)
  └──────────────────────────┘
```

### Repository Layout

```text
causality/
├── causality/
│   ├── trace_analysis.py          # Validation, normalization, median aggregation, DAG heuristics
│   └── evidence_reporting.py      # Evidence classification and adjusted-delta formatting
├── webapp/
│   ├── models.py                  # ComparisonRun persistence schema
│   ├── views.py                   # Request validation, ingestion dispatch, result rendering
│   └── jaeger_client.py           # Bounded Jaeger Query HTTP adapter
├── config/                        # Django settings, ASGI/WSGI entrypoints, URL routing
├── templates/causality/           # Spectrum dark-surface engineering workspace UI
└── tests/                         # 114 unit and integration tests across 5 test modules
```

---

## 4. Correctness Invariants & Resource Bounds

### Formal Invariants
* **DAG & Referential Integrity:** Duplicate `trace_id`s, intra-trace duplicate `span_id`s, dangling `parent_span_id` pointers, and parent cycles are rejected prior to analysis.
* **Strict Type & Interval Safety:** Boolean values masquerading as integers are rejected; spans with $t_{\text{end}} < t_{\text{start}}$ fail validation.
* **Deterministic Ordering:** Tied regression candidates resolve via deterministic tie-breaking so identical inputs always yield byte-identical rankings.
* **Measurement Preservation:** Heuristic adjustments (`adjusted_delta_ns`) augment rather than overwrite raw `baseline_median_ns`, `degraded_median_ns`, and `delta_ns`.
* **Failure Isolation:** Malformed payloads, size-limit violations, and upstream Jaeger timeouts return controlled HTTP errors without persisting partial `ComparisonRun` records.

### Operational Guardrails

| Boundary | Enforced Limit |
| :--- | ---: |
| Normalized JSON dataset size | `1 MiB` |
| Multipart HTTP request body | `3 MiB` |
| Jaeger Query response payload | `8 MiB` |
| Jaeger trace query count | `1–100 traces` |
| Jaeger upstream request timeout | `8 seconds` |

---

## 5. Verification & Test Suite

The test suite (**114 passing tests** verified across `test_trace_ingestion.py`, `test_evidence_reporting.py`, `test_web_workflow.py`, `test_comparison_persistence.py`, and `test_web_limits.py`) validates DAG edge cases, descendant discounting, malformed payload rejection, and ORM persistence.

```powershell
# Run full test suite
python -m pytest -q

# Verify Django system configuration, migrations, and deployment posture
python manage.py check
python manage.py makemigrations --check --dry-run
python manage.py check --deploy
```

---

## 6. Local Development & Deployment

### Local Setup (PowerShell)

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

Navigate to `http://127.0.0.1:8000/`. Without a running Jaeger instance, paste-JSON and JSON file-upload workflows remain fully operational over local SQLite.

### Production Deployment (Render)

* **Build Command:** `pip install -r requirements.txt && python manage.py collectstatic --noinput`
* **Start Command:** `python manage.py migrate && gunicorn config.wsgi:application`

| Environment Variable | Purpose |
| :--- | :--- |
| `SECRET_KEY` | Cryptographic signing key (injected via host secret store) |
| `DEBUG` | Must be set to `False` in production |
| `ALLOWED_HOSTS` | Comma-separated permitted hostnames |
| `DATABASE_URL` | PostgreSQL connection URI |
| `JAEGER_QUERY_URL` | Network-reachable Jaeger Query base URL (note: `localhost` resolves to the container itself in hosted environments) |
| `SECURE_HSTS_SECONDS` | HTTP Strict Transport Security TTL once HTTPS is verified |

---

## 7. Methodological Limitations

* **Distributional Scope:** Median comparisons resist outlier skew but do not capture tail-latency regressions ($p_{95}/p_{99}$), multimodal distributions, or sample-size statistical significance.
* **Critical-Path Parallelism:** Descendant regression discounting uses additive call-tree heuristics and does not yet isolate critical-path spans from concurrent sibling fan-out.
* **Identity Stability:** Operations are keyed strictly on `(service_name, operation_name)`; instrumentation renames across deployments prevent cross-run matching.
* **Data Sensitivity & Access Control:** Persisted `ComparisonRun` payloads store raw trace metadata without multi-tenant authentication; sanitize sensitive span attributes and restrict database access accordingly.
* 
