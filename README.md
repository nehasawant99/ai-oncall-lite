```markdown
# AI On-Call Engineer Lite **Homingo Hack Days** hackathon**

Lightweight incident triage and runbook enrichment service built with **FastAPI**, **SQLite (WAL mode)**, **Bootstrap 5**, and **Olostep Search API** (with optional **Gemini** LLM triage and deterministic rule-based fallback) for **Homingo Hack Days**.

---

## Problem

During production incidents, on-call engineers spend valuable time parsing noisy logs, identifying root causes, checking whether a remediation is safe to automate or requires human approval, and searching for relevant runbooks under pressure. Heavyweight incident platforms often require complex infrastructure or fail when external APIs are unavailable.

## Solution

**AI On-Call Engineer Lite** provides a fast, self-contained incident triage pipeline and web dashboard that:

- Analyzes raw incident logs via Gemini (`gemini-2.5-flash` when `GEMINI_API_KEY` is set) with a deterministic rule-based fallback across common operational failures (port conflicts, SQLite lock contention, SSH brute-force spikes, JWT/auth issues, upstream timeouts, OOM kills, missing environment variables, expired TLS certificates, disk exhaustion, and invalid SQL column errors).
- Evaluates remediation safety (`verified_safe_fix` vs. `needs_human_approval`) to enforce human approval gates on higher-risk actions.
- Enriches incidents with live runbook links via the **Olostep Search API** (`https://api.olostep.com/v1/searches`) when `OLOSTEP_API_KEY` is configured in `.env`, while degrading gracefully when offline or without keys.
- Tracks a structured 3-step execution pipeline (`1. inspect_logs`, `2. lookup_runbooks`, `3. apply_fix`) and persists incidents in SQLite with `WAL` journal mode enabled.

---

## What Is Working Now

- **Incident Triage & Persistence (`POST /triage`, `GET /incidents`):** Classifies logs, records severity (`P1`/`P2`), proposes fixes, generates structured `tool_steps` and `runbook_links`, and stores incidents in `incidents.db`.
- **Olostep Runbook Enrichment:** Automatically loads `OLOSTEP_API_KEY` from `.env` on startup without extra dotenv dependencies and attaches runbook reference links when available.
- **Health & Database Concurrency (`GET /health`):** Verifies SQLite connectivity with `PRAGMA journal_mode=WAL;` and `PRAGMA busy_timeout=5000;` and reports key configuration flags.
- **Interactive Dashboard (`/`):** Displays summary metrics (**Total Incidents**, **Safe Auto-Fixes**, **Avg Triage Time**), live incident simulation, custom log submission, status filters (**All**, **Safe Auto-Fix**, **Needs Approval**), tool pipeline steps, and clickable runbook links.
- **Benchmark Harness (`test_incidents.py`):** Runs batch log cases from `sample_logs.jsonl` and reports root-cause accuracy, average latency, safe auto-fix vs. human escalation counts, and Olostep enrichment coverage.

---

## Project Structure

```text
ai-oncall-lite/
├── app.py              # FastAPI app, triage logic, Olostep search, SQLite WAL setup, /health, /triage, /incidents
├── index.html          # Bootstrap 5 dark-mode incident triage dashboard
├── test_incidents.py   # Benchmark runner against a live local server
├── sample_logs.jsonl   # Sample incident log test cases
├── .env                # Local environment variables (gitignored)
└── .gitignore          # Ignores .venv/, .env, incidents.db*, __pycache__/

```

---

## Setup & Running Locally

### 1. Create Virtual Environment & Install Dependencies

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install fastapi uvicorn httpx pydantic

```

### 2. Configure `.env`

Create a `.env` file in the project root (do **not** commit `.env`):

```env
OLOSTEP_API_KEY=your_olostep_api_key_here

```

### 3. Start the Server

```bash
source .venv/bin/activate
python3 -m uvicorn app:app --reload

```

Open `http://127.0.0.1:8000` in your browser.

### 4. Run Health Check & Benchmark

In a second terminal with `.venv` activated:

```bash
curl -s [http://127.0.0.1:8000/health](http://127.0.0.1:8000/health)
python3 test_incidents.py

```

---

## Remaining / Future Improvements

* **Interactive Approval & Resolution Actions:** Add endpoints and UI actions to approve (`needs_human_approval` -> `approved`) or mark incidents `resolved` directly from the dashboard.
* **Alert Deduplication & Rate Limiting:** Group repeated identical alerts within a short time window and cache/throttle external search calls to reduce latency and API credit usage.
* **Repository Layer & Filtering:** Extract SQLite queries into a dedicated storage module and add query filters (severity, status, pagination) on `GET /incidents`.
* **Automated Test Suite:** Add standalone `pytest` / `TestClient` tests covering offline/missing-key fallbacks, schema migrations, and database persistence.

```

```
