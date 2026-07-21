# AGENTS.md

## Cursor Cloud specific instructions

Single-file FastAPI service (`main.py`) that generates French short-video scripts via Google Gemini (`google-generativeai`). Intended for Cloud Run.

Run locally: `.venv/bin/uvicorn main:app --host 0.0.0.0 --port 8080` (pick any free port; 8080 avoids clashes with other repos in this workspace).

Non-obvious caveats:
- `GET /` is a health check and works without any key: `{"message":"Script-maker service is running!"}`.
- `POST /generate`, `/improve`, `/lint`, `/export` call Gemini and require `GEMINI_API_KEY`. `ask_gemini()` runs BEFORE the JSON fallback in `/generate`, so with no/invalid key `/generate` returns HTTP 500 (not the local fallback). Provide `GEMINI_API_KEY` to exercise generation.
- No automated tests. `google-generativeai` prints a deprecation warning on startup — harmless.
