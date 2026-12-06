# AI On-Call Engineer Lite

Lightweight incident triage service and Bootstrap 5 dashboard for **Homingo Edition 01 (Track B3: The AI on-call engineer)** that turns raw error logs into root-cause diagnoses, gated remediation steps, and live operational metrics.

## Demo & Dashboard Preview
<!-- Paste your dashboard screenshot here (e.g., ![AI On-Call Engineer Lite Dashboard](Screenshot 2026-11-25 at 7.21.13 PM.png)) -->
Details: ![Benchmark summary](<Screenshot 2026-12-06 at 1.05.50 PM.png>)

## Problem & Solution
* **Problem:** During outages, manually reading noisy logs slows down response—while unguarded auto-remediation scripts can accidentally break live services or make unwanted changes.
* **Solution:** A modular Python + FastAPI + SQLite pipeline that ingests error log windows (`POST /triage`), identifies root causes and fixes (using Gemini API when `GEMINI_API_KEY` is configured, with a deterministic rule-based fallback), gates actions into `verified_safe_fix` vs. `needs_human_approval`, tracks incident resolution (`PATCH /incidents/{id}`), and serves aggregate metrics (`GET /summary`).

## How It Works
`Error Logs (POST /triage)` → `Root-Cause & Fix Triage (LLM / Rule Fallback)` → `Safety Gate (Safe vs. Human Approval)` → `SQLite Persistence & Bootstrap Console (GET /)`

* **Key Endpoints:** `GET /` (dashboard), `POST /triage` (ingest & classify), `GET /incidents` (list stored incidents), `PATCH /incidents/{id}` (approve/resolve), and `GET /summary` (counts, latency, and breakdowns).

## Quickstart
1. Create a virtual environment and install dependencies:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install fastapi uvicorn httpx



Screenshot 2026-11-25 at 7.21.13 PM.png