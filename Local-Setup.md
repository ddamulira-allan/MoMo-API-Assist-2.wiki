# Local Setup and Operating Modes

## Prerequisites

- Python 3.x with `venv`
- Optional: `GEMINI_API_KEY` for full AI answers
- Optional: MTN MoMo sandbox or production credentials for live lookups

## Quickstart

Create a virtual environment and install dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Optionally copy `.env.example` to `.env` and add environment variables. `.env` is gitignored; do not commit or share it.

Start the FastAPI server:

```bash
uvicorn app.main:app --reload
```

Open http://localhost:8000 in your browser. Restart the server after modifying `.env`.

## Operating Modes

| Mode | Required Environment Variables | Capabilities |
|---|---|---|
| Limited Local Mode | None | Built-in error code lookups and basic sandbox setup guidance. Live MoMo lookups are unavailable. |
| AI Knowledge Mode | `GEMINI_API_KEY` | Full Gemini-powered answers guided by `knowledge.md` and model knowledge. No live account or transaction lookups. |
| Full Live Mode | `GEMINI_API_KEY`, `MOMO_API_USER`, `MOMO_API_KEY`, `MOMO_COLLECTION_KEY`, `MOMO_DISBURSEMENT_KEY` | Full AI guidance plus live MoMo account and transaction lookups. |
