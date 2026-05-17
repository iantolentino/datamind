# DataMind — AI-Powered ETL & Document Intelligence Platform
### Claude Code Build Guide (Full Spec)

> **Resume Project for:** Python Software Developer @ Swak BPO Corp.
> **Cost:** $0 — All free tools and services
> **Deployable at:** Streamlit Community Cloud (public URL) + Docker Compose (local demo)

---

## 1. Project Summary

DataMind is a web-based platform that demonstrates production-level Python skills including:
- ETL pipelines with data validation
- FastAPI REST backend
- RAG-based document Q&A using Groq (free LLM) + ChromaDB + sentence-transformers
- Streamlit frontend deployable for free
- Docker Compose for containerized local demo
- GitHub Actions CI/CD

**The same services layer is shared by both FastAPI and Streamlit**, so the app works in two modes:
- **Streamlit Cloud mode** — Streamlit calls Python modules directly (no HTTP needed)
- **Docker mode** — FastAPI + Streamlit run as separate containers via Docker Compose

---

## 2. Tech Stack

| Layer | Tool | Why |
|---|---|---|
| Language | Python 3.11+ | Required |
| Backend API | FastAPI 0.111+ | JD requirement |
| Frontend | Streamlit 1.35+ | Free deployment |
| LLM | Groq API (llama3-8b-8192) | Free tier, no CC |
| Embeddings | sentence-transformers (all-MiniLM-L6-v2) | Local, free |
| Vector DB | ChromaDB 0.5+ | Local, persistent |
| Relational DB | SQLite via SQLAlchemy 2.0+ | Zero config, PostgreSQL-compatible ORM |
| Data Processing | Pandas 2.0+ | JD requirement |
| Validation | Pydantic v2 | Built into FastAPI |
| Scheduler | APScheduler 3.10+ | Lightweight pipeline scheduler |
| Container | Docker + Docker Compose | JD requirement |
| CI/CD | GitHub Actions | JD requirement |
| Deployment | Streamlit Community Cloud | Free, public URL |

---

## 3. Project Folder Structure

```
datamind/
├── app/
│   ├── __init__.py
│   ├── models/
│   │   ├── __init__.py
│   │   ├── database.py          # SQLAlchemy engine, Base, session
│   │   └── schemas.py           # Pydantic v2 request/response schemas
│   ├── services/
│   │   ├── __init__.py
│   │   ├── db_service.py        # DB CRUD operations
│   │   ├── etl_service.py       # CSV ingestion, transform, validate, store
│   │   ├── llm_service.py       # Groq API wrapper
│   │   ├── embedding_service.py # sentence-transformers wrapper
│   │   └── rag_service.py       # ChromaDB + LLM Q&A
│   └── api/
│       ├── __init__.py
│       ├── main.py              # FastAPI app entry point
│       └── routers/
│           ├── __init__.py
│           ├── etl.py           # /etl endpoints
│           ├── rag.py           # /rag endpoints
│           └── pipelines.py     # /pipelines endpoints
├── frontend/
│   └── streamlit_app.py         # Streamlit multi-page app
├── data/
│   ├── .gitkeep
│   ├── uploads/                 # Uploaded CSVs (gitignored)
│   └── chroma_db/               # ChromaDB persistence (gitignored)
├── tests/
│   ├── __init__.py
│   ├── conftest.py              # Pytest fixtures
│   ├── test_etl_service.py
│   ├── test_rag_service.py
│   └── test_api.py
├── .github/
│   └── workflows/
│       └── ci.yml               # GitHub Actions
├── docker-compose.yml
├── Dockerfile.api               # FastAPI container
├── Dockerfile.frontend          # Streamlit container
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

---

## 4. Environment Variables

### `.env.example` (commit this)
```env
# Groq API — get free key at https://console.groq.com
GROQ_API_KEY=your_groq_api_key_here

# LLM model to use (free on Groq)
GROQ_MODEL=llama3-8b-8192

# Embedding model (local, no API needed)
EMBEDDING_MODEL=all-MiniLM-L6-v2

# Database path
DATABASE_URL=sqlite:///./data/datamind.db

# ChromaDB path
CHROMA_PATH=./data/chroma_db

# API base URL (used by Streamlit in Docker mode)
API_BASE_URL=http://localhost:8000

# Mode: "direct" (Streamlit Cloud) or "api" (Docker)
APP_MODE=direct
```

### `.gitignore` entries to include
```
.env
data/uploads/
data/chroma_db/
data/*.db
__pycache__/
*.pyc
.pytest_cache/
```

---

## 5. Database Schema (SQLAlchemy models in `app/models/database.py`)

### Table: `pipeline_runs`
```
id            INTEGER PRIMARY KEY AUTOINCREMENT
name          VARCHAR(255) NOT NULL           # e.g. "sales_q1.csv"
status        VARCHAR(50) NOT NULL            # "pending" | "running" | "success" | "failed"
rows_input    INTEGER
rows_output   INTEGER
rows_failed   INTEGER
error_message TEXT
created_at    DATETIME DEFAULT now()
updated_at    DATETIME DEFAULT now()
```

### Table: `pipeline_columns`
```
id            INTEGER PRIMARY KEY AUTOINCREMENT
run_id        INTEGER FK → pipeline_runs.id
column_name   VARCHAR(255)
dtype         VARCHAR(100)
null_count    INTEGER
unique_count  INTEGER
```

### Table: `documents`
```
id            INTEGER PRIMARY KEY AUTOINCREMENT
filename      VARCHAR(255)
chunk_count   INTEGER
collection_name VARCHAR(255)
created_at    DATETIME DEFAULT now()
```

---

## 6. Service Layer Specs

### `app/services/db_service.py`
- `create_pipeline_run(name) → PipelineRun`
- `update_pipeline_run(run_id, status, rows_input, rows_output, rows_failed, error_message) → PipelineRun`
- `get_all_runs() → List[PipelineRun]`
- `get_run_by_id(run_id) → PipelineRun`
- `save_column_stats(run_id, stats: list[dict])`
- `save_document(filename, chunk_count, collection_name) → Document`
- `get_all_documents() → List[Document]`

---

### `app/services/etl_service.py`

**Purpose:** Ingest a CSV file, validate it, transform it, store stats in DB.

**Functions:**
```python
def run_etl_pipeline(file_path: str, run_id: int) -> dict:
    """
    Steps:
    1. Read CSV with pandas
    2. Validate: check for empty dataframe, missing columns
    3. Transform:
       - Strip whitespace from string columns
       - Convert obvious date columns (col name contains 'date') to datetime
       - Drop fully duplicate rows
       - Fill numeric nulls with column median
    4. Collect column stats (name, dtype, null_count, unique_count)
    5. Save stats to DB via db_service
    6. Update pipeline_run with row counts and status
    7. Return summary dict
    """
```

```python
def validate_csv(df: pd.DataFrame) -> tuple[bool, str]:
    """Returns (is_valid: bool, message: str)"""
```

```python
def get_column_stats(df: pd.DataFrame) -> list[dict]:
    """Return list of {column_name, dtype, null_count, unique_count}"""
```

---

### `app/services/embedding_service.py`

**Purpose:** Generate text embeddings using sentence-transformers (runs locally).

```python
from sentence_transformers import SentenceTransformer

_model = None  # Lazy-loaded singleton

def get_model() -> SentenceTransformer:
    global _model
    if _model is None:
        _model = SentenceTransformer(os.getenv("EMBEDDING_MODEL", "all-MiniLM-L6-v2"))
    return _model

def embed_texts(texts: list[str]) -> list[list[float]]:
    model = get_model()
    return model.encode(texts, show_progress_bar=False).tolist()
```

---

### `app/services/llm_service.py`

**Purpose:** Wrapper for Groq API calls.

```python
from groq import Groq

def get_client() -> Groq:
    return Groq(api_key=os.getenv("GROQ_API_KEY"))

def chat_completion(messages: list[dict], system_prompt: str = None) -> str:
    """
    Call Groq API.
    messages format: [{"role": "user", "content": "..."}]
    Returns: response text string
    Raises: Exception with message if API call fails
    """
    client = get_client()
    full_messages = []
    if system_prompt:
        full_messages.append({"role": "system", "content": system_prompt})
    full_messages.extend(messages)
    
    response = client.chat.completions.create(
        model=os.getenv("GROQ_MODEL", "llama3-8b-8192"),
        messages=full_messages,
        max_tokens=1024,
    )
    return response.choices[0].message.content
```

---

### `app/services/rag_service.py`

**Purpose:** Index documents and answer questions using RAG.

```python
import chromadb
from app.services.embedding_service import embed_texts
from app.services.llm_service import chat_completion

def get_chroma_client():
    return chromadb.PersistentClient(path=os.getenv("CHROMA_PATH", "./data/chroma_db"))

def index_document(text: str, filename: str, collection_name: str = "documents") -> int:
    """
    Steps:
    1. Split text into chunks of ~500 chars with 50-char overlap
    2. Embed all chunks using embed_texts()
    3. Store in ChromaDB collection with metadata {filename, chunk_index}
    4. Return number of chunks stored
    """

def chunk_text(text: str, chunk_size: int = 500, overlap: int = 50) -> list[str]:
    """Split text into overlapping chunks"""

def query_documents(question: str, collection_name: str = "documents", n_results: int = 5) -> str:
    """
    Steps:
    1. Embed the question using embed_texts()
    2. Query ChromaDB for top n_results similar chunks
    3. Build a context string from retrieved chunks
    4. Call chat_completion() with:
       - system: "You are a helpful assistant. Answer based only on the provided context."
       - user: f"Context:\n{context}\n\nQuestion: {question}"
    5. Return the LLM answer string
    """

def list_collections() -> list[str]:
    """Return list of collection names in ChromaDB"""

def delete_collection(collection_name: str) -> bool:
    """Delete a ChromaDB collection. Return True if successful."""
```

---

## 7. FastAPI Endpoints (`app/api/`)

### `app/api/main.py`
```python
from fastapi import FastAPI
from app.api.routers import etl, rag, pipelines
from app.models.database import Base, engine

app = FastAPI(
    title="DataMind API",
    description="AI-Powered ETL & Document Intelligence Platform",
    version="1.0.0"
)

Base.metadata.create_all(bind=engine)

app.include_router(pipelines.router, prefix="/pipelines", tags=["Pipelines"])
app.include_router(etl.router, prefix="/etl", tags=["ETL"])
app.include_router(rag.router, prefix="/rag", tags=["RAG"])

@app.get("/health")
def health_check():
    return {"status": "ok", "service": "DataMind API"}
```

---

### `app/api/routers/etl.py`

| Method | Path | Description |
|---|---|---|
| POST | `/etl/upload` | Upload CSV file, trigger ETL pipeline. Returns run_id. |
| GET | `/etl/preview/{run_id}` | Get column stats for a completed run |

**POST `/etl/upload`**
- Accepts: `multipart/form-data` with field `file` (CSV)
- Saves file to `data/uploads/`
- Creates pipeline_run record
- Runs `etl_service.run_etl_pipeline()` synchronously
- Returns: `{ run_id, status, rows_input, rows_output, rows_failed }`

---

### `app/api/routers/pipelines.py`

| Method | Path | Description |
|---|---|---|
| GET | `/pipelines/` | List all pipeline runs (newest first) |
| GET | `/pipelines/{run_id}` | Get single pipeline run with column stats |
| DELETE | `/pipelines/{run_id}` | Delete a pipeline run record |

---

### `app/api/routers/rag.py`

| Method | Path | Description |
|---|---|---|
| POST | `/rag/upload` | Upload a text or PDF file, index it into ChromaDB |
| POST | `/rag/query` | Ask a question, returns LLM answer |
| GET | `/rag/documents` | List all indexed documents |
| DELETE | `/rag/documents/{doc_id}` | Remove document from DB (not ChromaDB collection) |

**POST `/rag/upload`**
- Accepts: `multipart/form-data` with field `file` (.txt or .pdf)
- For PDF: extract text using `pypdf`
- Calls `rag_service.index_document()`
- Saves document record to DB
- Returns: `{ doc_id, filename, chunk_count }`

**POST `/rag/query`**
- Body: `{ "question": "string", "collection_name": "documents" }`
- Calls `rag_service.query_documents()`
- Returns: `{ "answer": "string", "question": "string" }`

---

## 8. Streamlit Frontend (`frontend/streamlit_app.py`)

Use `st.set_page_config(layout="wide")`. Use sidebar for navigation.

### Pages (use `st.sidebar.radio` for navigation)

#### Page 1: 🏠 Dashboard
- Title: "DataMind — Pipeline & AI Intelligence Hub"
- Show 3 metric cards: Total Runs, Success Rate %, Total Documents Indexed
- Show a table of recent pipeline runs (last 10) with status color coding
  - Green badge for "success", Red for "failed", Yellow for "running"
- Pull data by calling `db_service.get_all_runs()` directly (direct mode)

#### Page 2: 📤 Upload & ETL
- Header: "Run ETL Pipeline"
- `st.file_uploader` accepting CSV files only
- On upload, show a spinner: "Running ETL pipeline..."
- Call `etl_service.run_etl_pipeline()` directly
- After success: show `st.success()` with row counts
- Show column stats in a `st.dataframe()` table
- Show a `st.expander("View Data Preview")` with first 50 rows

#### Page 3: 📊 Pipeline Monitor
- Header: "Pipeline Run History"
- Show all runs in a table with columns: Name, Status, Rows In, Rows Out, Rows Failed, Created At
- On row click (use `st.selectbox` to pick a run), show column-level stats below
- Add a "Delete Run" button that calls `db_service` directly

#### Page 4: 🤖 Document Q&A (RAG)
- Header: "Ask Your Documents"
- Left column (40%): 
  - File uploader for .txt and .pdf
  - On upload: index document, show success message with chunk count
  - Show list of indexed documents in a table
- Right column (60%):
  - `st.text_area` for the question input
  - "Ask" button
  - Show answer in a styled box (`st.info()` or custom HTML)
  - Show a spinner while waiting: "Searching documents and generating answer..."

#### Page 5: 🔌 API Docs
- Header: "FastAPI Reference"
- Static info page explaining:
  - How to run the API locally: `uvicorn app.api.main:app --reload`
  - Link to Swagger UI: `http://localhost:8000/docs`
  - Show example curl commands for each endpoint
  - Show the full API endpoint table

---

## 9. `requirements.txt`

```
fastapi==0.111.0
uvicorn[standard]==0.30.0
streamlit==1.35.0
sqlalchemy==2.0.30
pandas==2.2.2
pydantic==2.7.1
python-multipart==0.0.9
groq==0.9.0
sentence-transformers==3.0.0
chromadb==0.5.0
pypdf==4.2.0
apscheduler==3.10.4
python-dotenv==1.0.1
pytest==8.2.0
httpx==0.27.0
```

---

## 10. Docker Setup

### `Dockerfile.api`
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN mkdir -p data/uploads data/chroma_db
CMD ["uvicorn", "app.api.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### `Dockerfile.frontend`
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
ENV APP_MODE=direct
CMD ["streamlit", "run", "frontend/streamlit_app.py", "--server.port=8501", "--server.address=0.0.0.0"]
```

### `docker-compose.yml`
```yaml
version: "3.9"
services:
  api:
    build:
      context: .
      dockerfile: Dockerfile.api
    ports:
      - "8000:8000"
    env_file: .env
    volumes:
      - ./data:/app/data

  frontend:
    build:
      context: .
      dockerfile: Dockerfile.frontend
    ports:
      - "8501:8501"
    env_file: .env
    environment:
      - APP_MODE=direct
    volumes:
      - ./data:/app/data
    depends_on:
      - api
```

---

## 11. GitHub Actions CI (`.github/workflows/ci.yml`)

```yaml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Set up Python 3.11
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install dependencies
        run: |
          pip install -r requirements.txt

      - name: Run tests
        env:
          GROQ_API_KEY: ${{ secrets.GROQ_API_KEY }}
          DATABASE_URL: sqlite:///./test.db
          CHROMA_PATH: ./test_chroma
        run: |
          pytest tests/ -v --tb=short

      - name: Lint check
        run: |
          pip install flake8
          flake8 app/ frontend/ tests/ --max-line-length=120 --ignore=E501,W503
```

---

## 12. Tests (`tests/`)

### `tests/conftest.py`
- Create a temporary SQLite database for testing
- Create a temporary ChromaDB path
- Provide a `TestClient` for FastAPI
- Clean up temp files after tests

### `tests/test_etl_service.py`
Test cases:
- `test_valid_csv_runs_successfully` — create a sample CSV, run ETL, assert status == "success"
- `test_empty_csv_fails_validation` — assert validation returns False
- `test_column_stats_correct` — assert null_count and unique_count are correct
- `test_duplicate_rows_dropped` — assert rows_output < rows_input when duplicates exist

### `tests/test_rag_service.py`
Test cases:
- `test_chunk_text_correct_size` — assert all chunks ≤ chunk_size
- `test_index_and_query_returns_answer` — index a short text, query it, assert answer is non-empty string
  - Note: this test requires GROQ_API_KEY; skip if not set using `pytest.mark.skipif`

### `tests/test_api.py`
Test cases:
- `test_health_check` — GET /health returns 200
- `test_upload_csv` — POST /etl/upload with sample CSV returns run_id
- `test_list_pipelines` — GET /pipelines/ returns list
- `test_rag_query` — POST /rag/query returns answer field

---

## 13. Streamlit Cloud Deployment

1. Push code to GitHub (public repo)
2. Go to [share.streamlit.io](https://share.streamlit.io)
3. Sign in with GitHub
4. New app → select repo → branch: `main` → Main file path: `frontend/streamlit_app.py`
5. In "Advanced settings" → add Secrets (same as .env):
   ```toml
   GROQ_API_KEY = "your_key_here"
   GROQ_MODEL = "llama3-8b-8192"
   EMBEDDING_MODEL = "all-MiniLM-L6-v2"
   DATABASE_URL = "sqlite:///./data/datamind.db"
   CHROMA_PATH = "./data/chroma_db"
   APP_MODE = "direct"
   ```
6. Deploy → get public URL like `https://datamind.streamlit.app`

> **Note:** On Streamlit Cloud, `data/` is ephemeral (resets on redeploy). That's fine for a demo — uploads and ChromaDB reset. The GitHub README should note this and show Docker for persistence.

---

## 14. Build Order (Do This in Sequence)

Follow this order to avoid import errors and missing dependencies:

1. **Scaffold** — Create all folders, empty `__init__.py` files, `.env`, `.gitignore`, `requirements.txt`
2. **Database models** — `app/models/database.py` and `app/models/schemas.py`
3. **DB service** — `app/services/db_service.py`
4. **ETL service** — `app/services/etl_service.py`
5. **Embedding service** — `app/services/embedding_service.py`
6. **LLM service** — `app/services/llm_service.py`
7. **RAG service** — `app/services/rag_service.py`
8. **FastAPI routers** — `app/api/routers/` (pipelines, etl, rag)
9. **FastAPI main** — `app/api/main.py`
10. **Tests** — `tests/` folder
11. **Streamlit app** — `frontend/streamlit_app.py`
12. **Docker** — `Dockerfile.api`, `Dockerfile.frontend`, `docker-compose.yml`
13. **GitHub Actions** — `.github/workflows/ci.yml`
14. **README.md** — Full project description, setup guide, screenshots section
15. **Deploy** — Push to GitHub, deploy to Streamlit Cloud

---

## 15. README.md Must Include

- Project title + one-line description
- Live demo badge linking to Streamlit Cloud URL
- GitHub Actions CI badge
- Tech stack badges (shields.io)
- Features list
- Architecture diagram (ASCII or image)
- Local setup instructions (clone → pip install → set .env → run)
- Docker Compose instructions
- API documentation link
- Screenshots section (add after building)
- Author section with LinkedIn / GitHub

---

## 16. Coding Standards

- Use **type hints** everywhere
- Use **Pydantic v2** models for all API request/response
- Use **SQLAlchemy 2.0 style** (not legacy 1.x)
- Use **dependency injection** for DB session in FastAPI (`Depends(get_db)`)
- Use `python-dotenv` to load `.env` in all services
- All services must have **docstrings**
- No hardcoded API keys — always `os.getenv()`
- Keep service functions **pure and testable** (no direct FastAPI imports in services)
- Use `logging` module, not `print()`, for server-side logs

---

*This guide is the single source of truth. Build exactly what is described here.*
