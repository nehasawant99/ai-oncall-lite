# AI On-Call Engineer Lite

**An AI-assisted incident triage and runbook enrichment tool built for Homingo Hack Days.**

AI On-Call Engineer Lite helps on-call engineers understand operational incidents faster by analyzing logs, identifying possible root causes, suggesting remediation steps, and finding relevant runbooks — all through a lightweight web dashboard.

---

## The Problem

When production systems fail, on-call engineers often need to:

- Investigate large amounts of application logs.
- Identify the possible root cause of an incident.
- Find relevant troubleshooting documentation.
- Decide whether a fix is safe to automate or needs human approval.

These steps can consume valuable time, especially during critical incidents or when external services are unavailable.

## Our Solution

**AI On-Call Engineer Lite** provides a lightweight incident investigation workflow that combines AI-assisted analysis with deterministic rule-based detection.

It helps engineers move from raw logs to structured incident information, suggested fixes, and relevant runbook references.

## Key Features

- **AI-Assisted Incident Triage:** Uses Gemini (`gemini-2.5-flash`) for log analysis when an API key is configured.
- **Rule-Based Fallback:** Continues to identify common operational failures when AI services are unavailable.
- **Root Cause Identification:** Handles scenarios such as port conflicts, SQLite locks, SSH brute-force spikes, authentication failures, upstream timeouts, OOM kills, missing environment variables, expired TLS certificates, disk exhaustion, and SQL errors.
- **Remediation Safety Checks:** Classifies proposed actions as `verified_safe_fix` or `needs_human_approval`.
- **Runbook Enrichment:** Uses the Olostep Search API to find relevant troubleshooting references.
- **Incident History:** Stores incident details in SQLite with WAL mode enabled.
- **Interactive Dashboard:** Displays incident summaries, severity, suggested fixes, execution steps, and runbook links.
- **Benchmark Testing:** Measures root-cause accuracy, average triage latency, remediation classification, and runbook enrichment coverage.

## Dashboard AI On-Call Engineer Lite:
<img width="1466" height="804" alt="Screenshot 2026-12-06 at 2 30 48 PM" src="https://github.com/user-attachments/assets/459a4fc1-0bc6-4a57-8d23-ab237675aebe" />

## How It Works

```text
       Raw Incident Logs
               |
               v
        Log Analysis
               |
               v
       Root Cause Detection
        /             \
       v               v
  Gemini AI       Rule-Based
  (Optional)       Fallback
        \             /
         v           v
        Incident Triage
               |
               v
       Runbook Enrichment
               |
               v
       Remediation Safety
         /           \
        v             v
   Safe Fix       Human Approval
               |
               v
       Save Incident in SQLite
               |
               v
        Dashboard Display
```

The service organizes the investigation into three pipeline steps:

1. `inspect_logs` – Analyze incident logs.
2. `lookup_runbooks` – Search for relevant troubleshooting references.
3. `apply_fix` – Represent the remediation stage with safety classification.

Higher-risk actions are flagged for human approval rather than treated as automatically safe.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend development |
| FastAPI | REST API |
| SQLite | Incident storage |
| SQLite WAL | Database concurrency |
| Bootstrap 5 | Dashboard UI |
| Gemini API | Optional AI-assisted triage |
| Olostep Search API | Runbook enrichment |
| HTML, CSS, JavaScript | Frontend |

## Project Structure

```text
ai-oncall-lite/
│
├── app.py              # FastAPI application and triage logic
├── index.html          # Incident management dashboard
├── test_incidents.py   # Benchmark testing script
├── sample_logs.jsonl   # Sample incident log cases
├── .env                # Local API configuration (not committed)
└── .gitignore          # Excluded files and directories
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/nehasawant99/ai-oncall-lite.git
cd ai-oncall-lite
```

### 2. Create a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install fastapi uvicorn httpx pydantic
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```env
OLOSTEP_API_KEY=your_olostep_api_key
GEMINI_API_KEY=your_gemini_api_key
```

Both integrations are optional. Gemini enables AI-assisted triage, while Olostep enables runbook search enrichment. The rule-based fallback supports incident analysis without Gemini.

**Keep your `.env` file private. Never commit API keys to GitHub.**

### 5. Start the application

```bash
python3 -m uvicorn app:app --reload
```

Open the dashboard:

```text
http://127.0.0.1:8000
```

### 6. Check application health

```bash
curl http://127.0.0.1:8000/health
```

### 7. Run the benchmark

Keep the application running and open another terminal:

```bash
source .venv/bin/activate
python3 test_incidents.py
```

The benchmark evaluates incident classification, triage latency, remediation safety decisions, and runbook enrichment coverage.

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Open incident dashboard |
| POST | `/triage` | Analyze and register an incident |
| GET | `/incidents` | Retrieve stored incidents |
| GET | `/health` | Check application and database health |

## Future Improvements

- Add interactive approval and incident resolution actions.
- Implement alert deduplication and rate limiting.
- Add severity-based filtering and pagination.
- Separate database operations into a dedicated repository layer.
- Expand automated tests for API responses, database persistence, and fallback scenarios.

## Hackathon Project

**Event:** Homingo Hack Days

**Project:** AI On-Call Engineer Lite

The project explores how AI-assisted analysis, rule-based detection, and runbook search can make incident investigation more structured and accessible.

---

**Built with Python, FastAPI, SQLite, and AI-assisted tooling.**
