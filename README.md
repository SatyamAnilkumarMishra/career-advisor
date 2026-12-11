# Career Advisor

AI career-intelligence platform combining Retrieval-Augmented Generation (RAG), resume parsing, skill-gap scoring, roadmap generation and job search. It ships as a FastAPI backend with Firebase authentication, a React and TypeScript frontend, a terminal CLI and a Model Context Protocol (MCP) server.

Live demo: https://career-advisor-web-vro2.onrender.com (free Render tier, so the first request after idle time can be slow)

## Features

| Module | Description |
|---|---|
| RAG Chat | Retrieves relevant chunks from an indexed PDF (the bundled career guide or a user-uploaded document) in ChromaDB and answers from that context. The model first decides whether retrieval is needed. |
| Resume Analyzer | Parses PDF, DOCX and TXT resumes, extracts skills, and returns an ATS-style summary with strengths, gaps and suggested target roles. |
| Skill Gap Matrix | Compares a candidate's skills with a target role and returns a readiness tier (high, medium, low) per skill. |
| Learning Roadmap | Generates a milestone-based curriculum for a chosen duration and focus skills. |
| Job Matcher | Searches live listings through the Adzuna API, with a bundled dataset as fallback when no credentials are set. |
| User Data | Stores each signed-in user's history, conversation and latest results in Firestore, isolated by user ID. |
| MCP Server | Exposes the career tools over stdio for MCP clients such as Claude Desktop and Claude Code. |

## Architecture

```
Browser (React 19, TypeScript, Vite)
        |  REST, Firebase ID token in the Authorization header
        v
FastAPI backend (backend/server.py)
        |-- auth.py             Firebase ID token verification
        |-- firestore_db.py     per-user history, conversations, results
        |-- rag_service.py      conversation and retrieval orchestration
        |-- rag_pipeline.py     PDF chunking, embeddings, Chroma store
        |-- career_tools.py     resume, skill-gap, roadmap and job logic
        |-- resume_pipeline.py  PDF, DOCX and TXT resume parsing
        |-- llm_providers.py    Groq and Gemini adapter
        |-- errors.py           exceptions, retry and backoff
        |-- tracing.py          optional LangSmith tracing
        |-- evaluation.py       LangSmith evaluation datasets
        |-- mcp_server.py       MCP tools over stdio
        |-- main.py             terminal CLI
        '-- config.py           environment settings, validated at startup
```

RAG data flow: PDF upload, `PyPDFLoader`, `RecursiveCharacterTextSplitter`, embeddings with `sentence-transformers/all-MiniLM-L6-v2`, persisted Chroma store. Embeddings are computed through the Hugging Face hosted Inference API (`HF_TOKEN`), so no local ML framework is loaded. At query time, the model decides whether retrieval is needed. If it is, a similarity search with a relevance threshold builds the context for the answer.

See [`ARCHITECTURE.md`](ARCHITECTURE.md) for the full breakdown.

## Tech Stack

- Backend: Python, FastAPI, Uvicorn, LangChain, ChromaDB, Groq or Google Gemini
- Embeddings: `sentence-transformers/all-MiniLM-L6-v2` via the Hugging Face Inference API
- Frontend: React 19, TypeScript, Vite
- Authentication and storage: Firebase Authentication, Cloud Firestore (in-memory fallback for local use)
- Observability: LangSmith tracing and evaluation (optional)
- Interfaces: REST API, terminal CLI, MCP server (stdio)
- Testing: pytest (115 tests)
- Deployment: Render

## Project Layout

```
career-advisor/
├── backend/             Python package: server, auth, RAG, tools, CLI, MCP
│   └── requirements.txt
├── frontend/            React and Vite app
├── tests/               Backend unit and integration tests
├── scripts/             Utility scripts
├── app.py               Project runner (api, cli, mcp, install, setup, status, doctor)
├── firestore.rules      Firestore security rules (per-user access)
├── render.yaml          Render deployment blueprint
├── pyproject.toml       Project, pytest, ruff and black configuration
├── package.json         Root npm wrapper (dev, build, preview)
└── .env.example
```

## Getting Started

### Prerequisites

- Python 3.10 or newer
- Node.js
- A Groq or Google Gemini API key
- A Hugging Face token with read access (required for RAG and document upload)
- A Firebase project (Authentication and Firestore), or development auth for local use

### 1. Backend

```bash
pip install -r backend/requirements.txt
python app.py setup
```

`python app.py setup` creates `.env` from `.env.example`. Set at least:

- `GROQ_API_KEY`, or `GOOGLE_API_KEY` with `LLM_PROVIDER=gemini`
- `HF_TOKEN`
- Firebase Admin credentials: either `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL` and `FIREBASE_PRIVATE_KEY`, or a single `FIREBASE_SERVICE_ACCOUNT_JSON`

On first start, `Career_Advisor_Guide_2025.pdf` is chunked, embedded and saved to `CHROMA_PERSIST_DIR` when `AUTO_INDEX_DEFAULT_DOCUMENT=true`. Later runs reuse the index. Delete the directory to rebuild it.

### 2. Frontend

Create `frontend/.env` with the Firebase web app settings:

```
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
```

```bash
cd frontend && npm install
```

In development the Vite server proxies `/api` to `http://127.0.0.1:8000`. For a deployed API, set `NEXT_PUBLIC_API_URL` at build time; `vite.config.ts` maps it into the build.

### 3. Verify

```bash
python app.py doctor
```

The preflight check runs in request order: configuration, LLM provider call, embeddings, Chroma, an end-to-end RAG answer and job search. Each stage prints PASS, FAIL, WARN or SKIP with a suggested fix. It exits non-zero on failure, so it can run in CI.

### 4. Run

```bash
python app.py api      # backend   http://127.0.0.1:8000
npm run dev            # frontend  http://localhost:3000
python app.py cli      # terminal CLI
python app.py mcp      # MCP server (stdio)
python app.py status   # environment diagnostics
```

### 5. Test

```bash
python -m pytest       # 115 backend tests
ruff check .           # lint
npm run build          # type-check and production build of the frontend
```

## Authentication and Data Isolation

- Every `/api` route except `/api/status` requires a Firebase ID token in the `Authorization: Bearer <token>` header. The backend verifies the token and takes the user ID from it. Client-supplied user IDs are never trusted.
- Each user's data is stored under `users/{uid}` in Firestore. `firestore.rules` allows access only to the signed-in owner and denies everything else by default.
- Without Firebase credentials, the backend falls back to an in-memory store and a development auth mode for local testing. Development tokens are accepted only when `ENABLE_DEV_AUTH=true` is set and Firebase Admin is not active. In-memory data is lost on restart.
- `tests/test_auth_isolation.py` covers per-user isolation.

## API

Base URL `http://127.0.0.1:8000`, OpenAPI docs at `/docs`.

| Method | Path | Auth | Purpose |
|---|---|---|---|
| GET | `/api/status` | No | Health and diagnostics |
| GET | `/api/auth/me` | Yes | Current user profile |
| GET | `/api/history` | Yes | List query history |
| POST | `/api/history` | Yes | Add a history entry |
| DELETE | `/api/history/{item_id}` | Yes | Delete one history entry |
| DELETE | `/api/history` | Yes | Clear all history |
| GET | `/api/chat/messages` | Yes | Get the stored conversation |
| POST | `/api/chat` | Yes | RAG-grounded chat turn |
| POST | `/api/chat/clear` | Yes | Reset the chat session |
| POST | `/api/resume/upload` | Yes | Upload a resume file |
| POST | `/api/resume/analyze` | Yes | Run resume analysis |
| POST | `/api/skill-gap` | Yes | Compute the skill-gap matrix |
| POST | `/api/roadmap` | Yes | Generate a learning roadmap |
| POST | `/api/jobs/search` | Yes | Search jobs (live or fallback dataset) |
| POST | `/api/documents/upload` | Yes | Upload and index a reference PDF |
| GET | `/api/user-data/latest` | Yes | Latest saved resume, skill-gap and roadmap results |
