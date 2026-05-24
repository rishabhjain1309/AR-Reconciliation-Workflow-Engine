# AR Reconciliation Workflow Engine

An asynchronous, **durable** Accounts Receivable reconciliation pipeline built in Python.

When a long-running process crashes halfway through 1000 records, most systems restart from zero. This engine **resumes from the last successful step** — no duplicate work, no data loss, no re-processing records that already completed.

Built on the same core concepts as [Temporal](https://temporal.io/) and [AWS Step Functions](https://aws.amazon.com/step-functions/), but implemented from scratch using FastAPI, SQLAlchemy async, and SQLite.

---

## What it does

Takes an ERP Accounts Receivable export CSV, runs it through a 4-stage reconciliation pipeline, and produces a labelled output with one of five decisions per record:

| Decision | Meaning |
|---|---|
| `APPROVE` | Balance matches, data is clean |
| `AUTO_ADJUST` | Tiny rounding delta (≤ $1.00), safe to correct automatically |
| `FLAG_REVIEW` | Suspected rounding error between systems |
| `QUARANTINE` | Data quality failure (over-applied amounts, bad FX rate, etc.) |
| `ESCALATE` | Significant mismatch, needs human investigation |

---

## Architecture

```
POST /workflows/submit  (FastAPI — returns workflow_id immediately)
        │
        ▼
WorkflowEngine.submit()      ← idempotency gate (duplicate-safe)
        │
        ▼  asyncio background task
DurableContext               ← SQLite-backed step registry
        │
  ┌─────┴────────────────────────────────────┐
  │              4-Stage Pipeline            │
  │                                          │
  │  [1] Ingestion       (sequential)        │
  │         │                                │
  │  [2] Matching ──┐   asyncio.gather()     │
  │                 ├── (parallel)           │
  │  [3] Validation─┘                        │
  │         │                                │
  │  [4] Decision routing  (sequential)      │
  └──────────────────────────────────────────┘
        │
        ▼
  reports/reconciliation_<id>_<ts>.csv
```

### How crash recovery works

Every side-effecting operation is wrapped in a `DurableContext.step()` call:

```
Normal:   PENDING → IN_PROGRESS → COMPLETED
Crash:    PENDING → IN_PROGRESS → [crash] → re-executes on restart → COMPLETED
Retry:    PENDING → IN_PROGRESS → FAILED(1) → IN_PROGRESS → COMPLETED
Exhaust:  PENDING → IN_PROGRESS → FAILED(1) → FAILED(2) → FAILED(N)
```

1. Before running a function → write `IN_PROGRESS` to `step_records` table
2. Run the function
3. On success → write `COMPLETED` + serialised result
4. On crash between steps 2 and 3 → row stays `IN_PROGRESS` (zombie step)
5. On restart → engine detects `IN_PROGRESS`, re-executes safely
6. `COMPLETED` rows are **never re-executed** — result is read from DB cache

---

## Project Structure

```
ar_reconciliation/
│
├── main.py                              ← entry point (uvicorn)
├── requirements.txt
├── pytest.ini
│
├── engine/
│   ├── database.py                      ← ORM models + async SQLite engine
│   ├── durable_context.py               ← step() primitive (core of crash recovery)
│   └── workflow_engine.py               ← lifecycle, background tasks, idempotency
│
├── workflow/
│   ├── ar_reconciliation_workflow.py    ← wires the 4 stages together
│   └── stages/
│       ├── ingestion.py                 ← Stage 1: CSV → ar_records (batched)
│       ├── matching.py                  ← Stage 2: ERP formula, delta (parallel)
│       ├── validation.py                ← Stage 3: 5 rule checks (parallel)
│       └── decision_router.py           ← Stage 4: 5-way routing + CSV export
│
├── api/
│   └── app.py                           ← FastAPI endpoints
│
├── config/
│   └── logging_config.py                ← structlog setup
│
├── data/
│   └── generate_ar.py                   ← synthetic ERP CSV generator
│
├── reports/                             ← output CSVs written here
└── tests/
    └── test_engine.py                   ← 16 tests
```

---

## Tech Stack

| Layer | Library | Why |
|---|---|---|
| API | FastAPI + Uvicorn | Async HTTP, automatic Swagger docs |
| Persistence | SQLAlchemy 2 async + aiosqlite | Async ORM, WAL mode for concurrent reads |
| Async | asyncio (gather + Semaphore) | Parallel stage execution |
| Data | pandas + numpy | CSV parsing, numeric coercion |
| Logging | structlog | Structured, levelled JSON output |
| Tests | pytest + pytest-asyncio | Async test support |

---

## Prerequisites

| Requirement | Version | Notes |
|---|---|---|
| Python | **3.12.x** | 3.13+ not supported (pandas wheel unavailable) |
| pip | Any recent | Comes with Python |
| Visual C++ Redistributable | 2022 | **Windows only** — required for `greenlet` DLL |

### Windows — install Visual C++ Redistributable first

If you skip this step you will get `DLL load failed while importing _greenlet`.

Download and run: **https://aka.ms/vs/17/release/vc_redist.x64.exe**

Then restart your terminal before continuing.

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/ar-reconciliation-engine.git
cd ar-reconciliation-engine
```

### 2. Create a Python 3.12 virtual environment

**Windows:**
```cmd
py -3.12 -m venv venv
venv\Scripts\activate
```

**macOS / Linux:**
```bash
python3.12 -m venv venv
source venv/bin/activate
```

### 3. Upgrade pip

```bash
python -m pip install --upgrade pip
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

> **Windows troubleshooting:** If you get a greenlet DLL error after installing, run:
> ```cmd
> pip uninstall greenlet sqlalchemy -y
> pip install greenlet==3.1.1
> pip install sqlalchemy==2.0.30
> ```

### 5. Verify greenlet loads (Windows only)

```bash
python -c "import greenlet; print('greenlet OK:', greenlet.__version__)"
```

Expected output: `greenlet OK: 3.1.1`

---

## Generate test data

If you don't have the Kaggle dataset, generate a synthetic 1000-row ERP export:

```bash
python data/generate_ar.py
```

Output:
```
✅  Generated 1000 rows → data/erp_export.csv
   Intentionally broken rows: 102 (10.2%)
```

Alternatively, download the real dataset from Kaggle:
[AI-Powered ERP AR Reconciliation](https://www.kaggle.com/datasets/asiryi/ai-powered-erp-ar-reconciliation)

Place the downloaded file at `data/erp_export.csv`.

---

## Running the server

```bash
python main.py
```

Expected output:
```
INFO:     Started server process [...]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
```

Open **http://localhost:8000/docs** for the interactive Swagger UI.

---

## API Usage

### Submit a CSV for reconciliation

```bash
curl -X POST http://localhost:8000/workflows/submit \
  -F "file=@data/erp_export.csv" \
  -F "idempotency_key=my-run-001"
```

Response (202 Accepted — returns immediately):
```json
{
  "workflow_id": "3f2a1b4c-...",
  "status": "CREATED",
  "idempotency_key": "my-run-001"
}
```

### Poll workflow status

```bash
curl http://localhost:8000/workflows/3f2a1b4c-...
```

Response when complete:
```json
{
  "workflow_id": "3f2a1b4c-...",
  "status": "COMPLETED",
  "total_records": 1000,
  "result_summary": {
    "ingestion":   { "total_records": 1000, "batches": 10 },
    "matching":    { "matched": 898, "mismatched": 102, "total": 1000 },
    "validation":  { "valid": 921, "invalid": 79, "total": 1000 },
    "decision":    { "decisions": { "APPROVE": 871, "ESCALATE": 48, "QUARANTINE": 63, "AUTO_ADJUST": 12, "FLAG_REVIEW": 6 }, "total": 1000 }
  }
}
```

### List all workflows

```bash
curl http://localhost:8000/workflows
```

### Inspect durable step records

Useful for verifying crash recovery — shows every atomic step that ran:

```bash
# All steps
curl http://localhost:8000/workflows/3f2a1b4c-.../steps

# Only failed steps
curl "http://localhost:8000/workflows/3f2a1b4c-.../steps?status=FAILED"
```

### Query reconciled records

```bash
# All ESCALATE records (paginated)
curl "http://localhost:8000/workflows/3f2a1b4c-.../records?decision=ESCALATE"

# All mismatched records, page 2
curl "http://localhost:8000/workflows/3f2a1b4c-.../records?match_status=MISMATCHED&page=2"
```

### Download report CSV

```bash
curl http://localhost:8000/workflows/3f2a1b4c-.../report -o reconciliation.csv
```

### Test idempotency (submit the same file twice)

```bash
# First submission — creates and runs a new workflow
curl -X POST http://localhost:8000/workflows/submit \
  -F "file=@data/erp_export.csv" \
  -F "idempotency_key=my-run-001"

# Second submission — returns the SAME workflow_id, pipeline does NOT re-run
curl -X POST http://localhost:8000/workflows/submit \
  -F "file=@data/erp_export.csv" \
  -F "idempotency_key=my-run-001"
```

Both calls return the same `workflow_id`. This is intentional and proves duplicate-safe submission.

---

## Running tests

```bash
pytest tests/ -v
```

Expected output:
```
tests/test_engine.py::test_step_idempotency                PASSED
tests/test_engine.py::test_sequence_ids_are_distinct       PASSED
tests/test_engine.py::test_retry_on_transient_failure      PASSED
tests/test_engine.py::test_exhausted_retries_raises        PASSED
tests/test_engine.py::test_workflow_idempotency            PASSED
tests/test_engine.py::test_decision_approve                PASSED
tests/test_engine.py::test_decision_quarantine_invalid     PASSED
tests/test_engine.py::test_decision_auto_adjust            PASSED
tests/test_engine.py::test_decision_escalate               PASSED
tests/test_engine.py::test_decision_flag_review_large_mismatch PASSED
tests/test_engine.py::test_decision_flag_review_rounding   PASSED
tests/test_engine.py::test_validation_clean_record         PASSED
tests/test_engine.py::test_validation_over_applied_invoice PASSED
tests/test_engine.py::test_validation_bad_exchange_rate    PASSED
tests/test_engine.py::test_validation_negative_balance     PASSED
tests/test_engine.py::test_full_pipeline                   PASSED

16 passed in ~3s
```

### What the tests cover

| Test | What it proves |
|---|---|
| `test_step_idempotency` | A COMPLETED step is never re-executed across restarts |
| `test_sequence_ids_are_distinct` | Two calls to the same stage get different step keys |
| `test_retry_on_transient_failure` | A flaky function succeeds on the 3rd attempt |
| `test_exhausted_retries_raises` | After N failures the step is marked FAILED in DB |
| `test_workflow_idempotency` | Duplicate submissions return the same workflow_id |
| `test_decision_*` | All 5 routing outcomes are reached by the correct conditions |
| `test_validation_*` | All 4 validation rules flag the right data quality issues |
| `test_full_pipeline` | End-to-end: 20-row CSV through all 4 stages, correct output |

---

## ERP Reconciliation Formula

The balance formula replicated from the ERP system:

```
computed_balance =
    (Invoice Total    - Invoice Applied)    × Invoice Exchange Rate
  - (Payment Total    - Payment Applied)    × Payment Exchange Rate
  - (Credit Total     - Credit Applied)     × Credit Exchange Rate
  + (Adjustment Total - Adjustment Applied) × Adjustment Exchange Rate
```

A record is **MATCHED** if `abs(computed_balance - customer_balance) ≤ 0.01`.

---

## Validation Rules

| Rule | Condition | What it means |
|---|---|---|
| Over-application | `applied > total + 0.01` | More applied than the original amount — integration ordering bug |
| FX rate out of range | `rate < 0.01` or `rate > 1000` | Corrupt or missing exchange rate |
| Rounding anomaly | `0 < abs(delta) ≤ 0.005` | Sub-cent difference — floating point rounding between systems |
| Negative balance | `customer_balance < 0` | Unapplied credit or data entry error |

---

## Design Concepts

### Why not restart from scratch on failure?

For a 1000-record dataset processed in batches of 100, a crash at batch 9 would waste 90% of completed work on restart. For production datasets with millions of records, this is unacceptable. The durable execution pattern solves this by checkpointing every atomic operation.

### How is this different from a simple retry?

A simple retry reruns the entire job. Durable execution reruns only the failed step. The distinction matters when steps have side effects (DB writes, API calls, file uploads) — re-running completed steps would create duplicates.

### Why SQLite instead of PostgreSQL?

SQLite with WAL mode handles this workload well — parallel readers, sequential writes, no network latency. Switching to PostgreSQL requires only changing `DB_URL` in `engine/database.py` and installing `asyncpg`:

```python
# PostgreSQL
DB_URL = "postgresql+asyncpg://user:pass@localhost/ar_db"
```

---

## Dataset

The project is designed for the Kaggle [AI-Powered ERP AR Reconciliation](https://www.kaggle.com/datasets/asiryi/ai-powered-erp-ar-reconciliation) dataset.

Required columns:

| Column | Description |
|---|---|
| `Customer ID` | Unique customer identifier |
| `Invoice Total` / `Invoice applied amount` / `Invoice exchange rate` | Invoice fields |
| `Payment Total` / `Payment applied amount` / `Payment exchange rate` | Payment fields |
| `Credit Total` / `Credit applied amount` / `Credit exchange rate` | Credit fields |
| `Adjustment Total` / `Adjustment applied amount` / `Adjustment exchange rate` | Adjustment fields |
| `Customer Balance` | ERP-reported balance to reconcile against |

---

## License

MIT License — see [LICENSE](LICENSE) for details.
