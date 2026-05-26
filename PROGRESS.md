# DataMind — Build Progress Tracker

> **Project:** AI-Powered ETL & Document Intelligence Platform
> **Target Job:** Python Software Developer @ Swak BPO Corp. 
> **Start Date:** ___________
> **Live URL:** *(add Streamlit Cloud URL when deployed)*
> **GitHub Repo:** *(add URL when created)*

---

## Current Status

| Area                   | Status        | Notes |
| ---------------------- | ------------- | ----- |
| Project scaffold       | ⬜ Not started |       |
| Database layer         | ⬜ Not started |       |
| ETL service            | ⬜ Not started |       |
| LLM + RAG service      | ⬜ Not started |       |
| FastAPI backend        | ⬜ Not started |       |
| Tests                  | ⬜ Not started |       |
| Streamlit frontend     | ⬜ Not started |       |
| Docker setup           | ⬜ Not started |       |
| GitHub Actions CI      | ⬜ Not started |       |
| Streamlit Cloud deploy | ⬜ Not started |       |
| README.md              | ⬜ Not started |       |

**Legend:** ⬜ Not started · 🔄 In progress · ✅ Done · ❌ Blocked

---

## Phase 1 — Setup & Scaffold

- [x] Create GitHub repo (name: `datamind`)
- [ ] Clone repo locally
- [ ] Create folder structure as per PROJECT_GUIDE.md Section 3
- [ ] Create all `__init__.py` files
- [ ] Create `requirements.txt` (exact versions from Section 9)
- [ ] Create `.env.example` (Section 4)
- [ ] Create `.gitignore` (Section 4)
- [ ] Sign up for Groq API at https://console.groq.com
- [ ] Copy API key into `.env` (never commit `.env`)
- [ ] Run `pip install -r requirements.txt` and confirm no errors
- [ ] Create `data/uploads/` and `data/chroma_db/` directories with `.gitkeep`

**Phase 1 done when:** `pip install` runs clean and folder structure matches the guide.

---

## Phase 2 — Database Layer

- [ ] `app/models/database.py` — SQLAlchemy engine, Base, get_db() session
- [ ] `app/models/database.py` — `PipelineRun` model (all columns from Section 5)
- [ ] `app/models/database.py` — `PipelineColumn` model
- [ ] `app/models/database.py` — `Document` model
- [ ] `app/models/schemas.py` — Pydantic v2 schemas for all models
- [ ] `app/services/db_service.py` — all CRUD functions from Section 6
- [ ] Manual test: run a Python script to create DB and insert a test row

**Phase 2 done when:** DB creates `datamind.db` and CRUD functions work in isolation.

---

## Phase 3 — ETL Service

- [ ] `app/services/etl_service.py` — `validate_csv()` function
- [ ] `app/services/etl_service.py` — `get_column_stats()` function
- [ ] `app/services/etl_service.py` — `run_etl_pipeline()` full function
  - [ ] Step: Read CSV with pandas
  - [ ] Step: Validate CSV
  - [ ] Step: Strip whitespace from strings
  - [ ] Step: Convert date columns to datetime
  - [ ] Step: Drop duplicate rows
  - [ ] Step: Fill numeric nulls with median
  - [ ] Step: Collect and save column stats to DB
  - [ ] Step: Update pipeline_run status in DB
- [ ] Manual test: create a sample CSV, run `run_etl_pipeline()`, check DB

**Phase 3 done when:** ETL runs on a real CSV and pipeline_run + pipeline_columns rows appear in DB.

---

## Phase 4 — AI / RAG Services

- [ ] `app/services/embedding_service.py` — lazy-loaded SentenceTransformer model
- [ ] `app/services/embedding_service.py` — `embed_texts()` function
- [ ] Manual test: embed a list of strings, print shape
- [ ] `app/services/llm_service.py` — `get_client()` Groq wrapper
- [ ] `app/services/llm_service.py` — `chat_completion()` function
- [ ] Manual test: call `chat_completion()` with "Say hello" and print result
- [ ] `app/services/rag_service.py` — `chunk_text()` function
- [ ] `app/services/rag_service.py` — `index_document()` function
- [ ] `app/services/rag_service.py` — `query_documents()` function
- [ ] `app/services/rag_service.py` — `list_collections()` and `delete_collection()`
- [ ] Manual test: index a short text file, query it, print the answer

**Phase 4 done when:** RAG returns a meaningful answer to a question about an indexed document.

---

## Phase 5 — FastAPI Backend

- [ ] `app/api/routers/pipelines.py` — all 3 endpoints
- [ ] `app/api/routers/etl.py` — upload and preview endpoints
- [ ] `app/api/routers/rag.py` — upload, query, list, delete endpoints
- [ ] `app/api/main.py` — mount all routers, health check, DB init
- [ ] Run `uvicorn app.api.main:app --reload`
- [ ] Open `http://localhost:8000/docs` and confirm all endpoints appear
- [ ] Test POST `/etl/upload` with a CSV file via Swagger UI
- [ ] Test POST `/rag/upload` with a .txt file via Swagger UI
- [ ] Test POST `/rag/query` with a question via Swagger UI
- [ ] Test GET `/pipelines/` returns list

**Phase 5 done when:** All endpoints respond correctly in Swagger UI.

---

## Phase 6 — Tests

- [ ] `tests/conftest.py` — temp DB, temp ChromaDB, FastAPI TestClient
- [ ] `tests/test_etl_service.py` — 4 test cases (see Section 12)
- [ ] `tests/test_rag_service.py` — 2 test cases
- [ ] `tests/test_api.py` — 4 test cases
- [ ] Run `pytest tests/ -v` — all tests pass
- [ ] Fix any failing tests

**Phase 6 done when:** `pytest tests/ -v` shows all green.

---

## Phase 7 — Streamlit Frontend

- [ ] `frontend/streamlit_app.py` — sidebar navigation setup
- [ ] Page 1: Dashboard (metrics + recent runs table)
- [ ] Page 2: Upload & ETL (file uploader + column stats + data preview)
- [ ] Page 3: Pipeline Monitor (full run history + detail view)
- [ ] Page 4: Document Q&A (file uploader + question input + answer display)
- [ ] Page 5: API Docs (static reference page)
- [ ] Run `streamlit run frontend/streamlit_app.py` locally
- [ ] Test all 5 pages manually
- [ ] Confirm ETL upload works end-to-end in UI
- [ ] Confirm RAG Q&A works end-to-end in UI

**Phase 7 done when:** All 5 pages work, no Python errors in terminal.

---

## Phase 8 — Docker

- [ ] `Dockerfile.api` — build and test
- [ ] `Dockerfile.frontend` — build and test
- [ ] `docker-compose.yml` — wire both services
- [ ] Run `docker-compose up --build`
- [ ] Confirm API accessible at `http://localhost:8000/docs`
- [ ] Confirm Streamlit accessible at `http://localhost:8501`
- [ ] Test ETL upload through Streamlit in Docker mode
- [ ] Test RAG Q&A through Streamlit in Docker mode

**Phase 8 done when:** `docker-compose up` starts both services and app is fully functional.

---

## Phase 9 — CI/CD & GitHub Actions

- [ ] `.github/workflows/ci.yml` — full workflow (Section 11)
- [ ] Add `GROQ_API_KEY` to GitHub repo Secrets
- [ ] Push to GitHub
- [ ] Confirm Actions tab shows workflow running
- [ ] Confirm all tests pass in CI
- [ ] Add CI badge to README

**Phase 9 done when:** Green checkmark on GitHub Actions after push to main.

---

## Phase 10 — Deployment

- [ ] Sign up at https://share.streamlit.io
- [ ] Connect GitHub repo
- [ ] Set secrets in Streamlit Cloud (Section 13)
- [ ] Deploy app
- [ ] Test live URL works
- [ ] Test ETL upload on live URL
- [ ] Test RAG Q&A on live URL
- [ ] Copy live URL to top of this file

**Phase 10 done when:** App is live at a public `*.streamlit.app` URL.

---

## Phase 11 — README & Polish

- [ ] README.md — project title and description
- [ ] README.md — live demo badge (Streamlit URL)
- [ ] README.md — CI badge (GitHub Actions)
- [ ] README.md — tech stack badges
- [ ] README.md — features list
- [ ] README.md — ASCII architecture diagram
- [ ] README.md — local setup instructions
- [ ] README.md — Docker Compose instructions
- [ ] README.md — screenshots (take screenshots of all 5 pages)
- [ ] README.md — author / contact section
- [ ] Final review: no hardcoded secrets, no debug code, clean comments

**Phase 11 done when:** README looks professional and project is ready to share.

---

## Decisions & Notes Log

*Use this section to record important decisions, blockers, or changes as you build.*

| Date | Note |
|---|---|
| | *(e.g. "Switched from pypdf to pdfminer for better text extraction")* |
| | |
| | |

---

## Known Issues / Blockers

*Track anything that is currently broken or waiting.*

| Issue | Status | Resolution |
|---|---|---|
| | | |

---

## What This Project Proves to the Interviewer

| JD Requirement | Where It's Demonstrated |
|---|---|
| ETL Pipelines | `etl_service.py`, Page 2 & 3 |
| FastAPI APIs | `app/api/` with full Swagger UI |
| LLM Integration (Groq) | `llm_service.py`, RAG page |
| Vector Search + RAG | `rag_service.py` + ChromaDB |
| Data Validation | `validate_csv()` + Pydantic schemas |
| Pandas | `etl_service.py` transforms |
| SQL (SQLite/SQLAlchemy) | `database.py` + `db_service.py` |
| Docker | `docker-compose.yml` + Dockerfiles |
| CI/CD | `.github/workflows/ci.yml` |
| Python Testing | `tests/` with pytest |
| Cloud Deploy | Streamlit Community Cloud (free) |
| Documentation | README, docstrings, Swagger UI |
