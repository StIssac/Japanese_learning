# AGENTS.md

## Cursor Cloud specific instructions

### Overview

Japanese Language Learning App: FastAPI backend (Python) + React/TypeScript frontend (Vite).

### Services

| Service | Command | Port | Notes |
|---------|---------|------|-------|
| Backend | `cd backend && source ../.venv/bin/activate && uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload` | 8000 | Uses SQLite (`dev.db`) by default when `DATABASE_URL` is not set |
| Frontend | `cd frontend && npx vite --host 0.0.0.0 --port 5173` | 5173 | Vite dev server proxies `/api` → `http://localhost:8000` |

Start the backend before the frontend. Both must be running for end-to-end testing.

### Important caveats

- The SQLAlchemy model originally used `metadata` as a column name, which is reserved. It was renamed to `event_metadata` (Python attribute) mapped to `"metadata"` (DB column). The Pydantic `StudyEventOut` schema uses `validation_alias="event_metadata"` to bridge this.
- The backend creates a SQLite `dev.db` file inside `backend/` when no `DATABASE_URL` is set. Delete it to reset state.
- A default user (id=1) is auto-created on startup via `ensure_default_user` in `main.py`.
- Missing `frontend/src/lib/api.ts` and `frontend/src/lib/audio.ts` were created as part of dev setup; they provide `logEvent`, `playBase64Audio`, and `recordAudio` helpers used by multiple pages.
- AI features (Flashcards generation, TTS, STT) require `OPENAI_API_KEY` or Azure OpenAI credentials. The app starts without them but those endpoints will fail.
- `tsconfig.json` lib was updated from `ES2020` to `ES2022` for `Array.at()` support.

### Lint / Type check / Build

- **TypeScript check:** `cd frontend && npx tsc --noEmit`
- **Frontend build:** `cd frontend && npx vite build`
- No dedicated linter (ESLint) is configured in this project.
- No automated test suites exist currently.
