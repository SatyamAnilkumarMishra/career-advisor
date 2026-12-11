# Career Advisor

Career Advisor is a career-guidance platform built on Retrieval-Augmented Generation (RAG). It provides document-grounded chat, resume analysis, skill-gap scoring, learning-roadmap generation and job search. The system consists of a FastAPI backend with Firebase authentication, a React and TypeScript frontend, a terminal client, and a Model Context Protocol (MCP) server that exposes the same tools to external AI clients.

Live demo: https://career-advisor-web-vro2.onrender.com
The demo runs on a free Render tier, so the first request after an idle period may be slow.

## Contents

- [Capabilities](#capabilities)
- [Architecture](#architecture)
- [Design Decisions](#design-decisions)
- [Tech Stack](#tech-stack)
- [Project Layout](#project-layout)
- [Getting Started](#getting-started)
- [Authentication and Data Isolation](#authentication-and-data-isolation)
- [API Reference](#api-reference)
- [MCP Integration](#mcp-integration)
- [Configuration](#configuration)
- [Evaluation](#evaluation)
- [Deployment](#deployment)
- [Known Limitations](#known-limitations)
- [Contributing](#contributing)

## Capabilities

| Module | Description |
|---|---|
| RAG chat | Answers questions from an indexed PDF (the bundled career guide or a user-uploaded document) stored in ChromaDB. The model first decides whether retrieval is needed for the question. |
| Resume analysis | Parses PDF, DOCX and TXT resumes and returns extracted skills, strengths, gaps, an ATS-style summary and suggested target roles. |
| Skill-gap matrix | Compares a candidate's skills with a target role and assigns a readiness tier (high, medium or low) per skill. |
| Learning roadmap | Produces a milestone-based curriculum for a chosen duration and set of focus skills. |
| Job search | Queries live listings through the Adzuna API, and falls back to a bundled dataset when no credentials are configured. |
| User data | Persists each signed-in user's history, conversation and latest analysis results in Firestore, scoped to that user. |
| MCP server | Exposes the career tools over stdio to MCP clients such as Claude Desktop and Claude Code. |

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
        |-- main.py             terminal client
        '-- config.py           environment settings, validated at startup
```

RAG pipeline:

1. A PDF is loaded with `PyPDFLoader` and split with `RecursiveCharacterTextSplitter`.
2. Each chunk is embedded with `sentence-transformers/all-MiniLM-L6-v2` through the Hugging Face hosted Inference API and written to a persisted Chroma store.
3. At query time the model decides whether the question needs document context.
4. If it does, a similarity search with a relevance threshold selects the chunks passed to the model as context.

See [`ARCHITECTURE.md`](ARCHITECTURE.md) for the full breakdown.

## Design Decisions

- **Hosted embeddings.** Embeddings are computed through the Hugging Face Inference API, so the backend process does not load a local ML framework. This keeps memory use low on small hosting tiers, at the cost of a network dependency for indexing and retrieval.
- **Server-side identity.** The backend verifies Firebase ID tokens and derives the user ID from the verified token. Client-supplied user IDs are never trusted. Firestore rules provide a second layer of per-user isolation.
- **Provider abstraction.** Groq and Gemini sit behind a single adapter and are selected through configuration. Requests use a timeout and bounded retries with backoff.
- **Fail-fast configuration.** Settings are loaded and validated once at startup, so a missing or malformed value stops the process with an actionable message instead of failing on the first request.
- **Scope control.** With `STRICT_CAREER_ONLY=true`, the assistant refuses questions outside career advice.
- **Graceful degradation.** Missing Firebase credentials fall back to an in-memory store, missing Adzuna credentials fall back to a bundled job dataset, and a missing `HF_TOKEN` disables only the RAG features.

## Tech Stack

- Backend: Python, FastAPI, Uvicorn, LangChain, ChromaDB, Groq or Google Gemini
- Embeddings: `sentence-transformers/all-MiniLM-L6-v2` via the Hugging Face Inference API
- Frontend: React 19, TypeScript, Vite
- Authentication and storage: Firebase Authentication, Cloud Firestore
- Observability: LangSmith tracing and evaluation (optional)
- Interfaces: REST API, terminal client, MCP server (stdio)
- Testing: pytest (115 tests)
- Deployment: Render

## Project Layout

```
career-advisor/
├── backend/             Python package: server, auth, RAG, tools, CLI, MCP
│   └── requirements.txt
├── frontend/            React and Vite application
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
- A Firebase project with Authentication and Firestore, or development auth for local use

### 1. Backend

```bash
pip install -r backend/requirements.txt
python app.py setup
```

`python app.py setup` creates `.env` from `.env.example`. Set at least:

- `GROQ_API_KEY`, or `GOOGLE_API_KEY` together with `LLM_PROVIDER=gemini`
- `HF_TOKEN`
- Firebase Admin credentials: either `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL` and `FIREBASE_PRIVATE_KEY`, or a single `FIREBASE_SERVICE_ACCOUNT_JSON`

When `AUTO_INDEX_DEFAULT_DOCUMENT=true`, the first start indexes `Career_Advisor_Guide_2025.pdf` into `CHROMA_PERSIST_DIR`. Later starts reuse the index. Delete the directory to rebuild it.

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

In development, the Vite server proxies `/api` to `http://127.0.0.1:8000`. To target a deployed API, set `NEXT_PUBLIC_API_URL` at build time. The variable name is retained for compatibility, and `vite.config.ts` maps it into the build.

### 3. Verify the setup

```bash
python app.py doctor
```

The preflight check runs these stages in order: configuration, LLM provider call, embeddings, Chroma, an end-to-end RAG answer and job search. Each stage reports PASS, FAIL, WARN or SKIP with a suggested fix. The command exits non-zero on failure, so it can be used in CI.

### 4. Run

```bash
python app.py api      # backend   http://127.0.0.1:8000
npm run dev            # frontend  http://localhost:3000
python app.py cli      # terminal client
python app.py mcp      # MCP server (stdio)
python app.py status   # environment diagnostics
```

### 5. Test and lint

```bash
python -m pytest       # 115 backend tests
ruff check .           # lint
npm run build          # type-check and production build of the frontend
```

## Authentication and Data Isolation

- Every `/api` route except `/api/status` requires a Firebase ID token in the `Authorization: Bearer <token>` header.
- User data is stored under `users/{uid}` in Firestore. `firestore.rules` grants access only to the signed-in owner and denies all other access by default.
- Without Firebase credentials, the backend uses an in-memory store and a development auth mode intended for local testing. Development tokens are accepted only when `ENABLE_DEV_AUTH=true` is set and Firebase Admin is not active. In-memory data does not survive a restart.
- `tests/test_auth_isolation.py` verifies per-user isolation.

## API Reference

Base URL `http://127.0.0.1:8000`. OpenAPI documentation is served at `/docs`.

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

## MCP Integration

The MCP server exposes five tools: `job_search`, `skill_gap_analyzer`, `resume_analyzer`, `career_roadmap_generator` and `analyze_uploaded_resume`.

Register it in `claude_desktop_config.json` or in any MCP client:

```json
{
  "mcpServers": {
    "career-advisor": {
      "command": "python",
      "args": ["-m", "backend.mcp_server"]
    }
  }
}
```

## Configuration

Settings are centralised in `backend/config.py` and validated at startup. The complete list is in `.env.example`.

| Variable | Default | Notes |
|---|---|---|
| `LLM_PROVIDER` | `groq` | `groq` or `gemini` |
| `GROQ_API_KEY` / `GOOGLE_API_KEY` | none | The key matching `LLM_PROVIDER` is required |
| `HF_TOKEN` | none | Required for RAG and document upload |
| `CHUNK_SIZE` / `CHUNK_OVERLAP` | `500` / `50` | RAG chunking |
| `MAX_CONTEXT_DOCS` | `3` | Chunks used per query |
| `RELEVANCE_SCORE_THRESHOLD` | `0.35` | Minimum similarity for a chunk to be used |
| `CHROMA_PERSIST_DIR` | `chroma_db` | Vector store location |
| `AUTO_INDEX_DEFAULT_DOCUMENT` | `true` | Index the default guide on first run (needs `HF_TOKEN`) |
| `STRICT_CAREER_ONLY` | `true` | Refuse questions outside career advice |
| `MAX_UPLOAD_SIZE_MB` / `MAX_RESUME_SIZE_MB` | `15` / `10` | Upload limits |
| `MAX_QUERY_LENGTH` | `2000` | Maximum chat query length |
| `MAX_HISTORY_TURNS` | `6` | Conversation memory window |
| `LLM_REQUEST_TIMEOUT_SECONDS` / `LLM_MAX_RETRIES` | `30` / `3` | External call resilience |
| `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL`, `FIREBASE_PRIVATE_KEY` | none | Firebase Admin credentials (or `FIREBASE_SERVICE_ACCOUNT_JSON`) |
| `ENABLE_DEV_AUTH` | `false` | Allow development tokens when Firebase Admin is not active |
| `LANGSMITH_TRACING` | `false` | Enable LangSmith tracing and evaluation |
| `ADZUNA_APP_ID` / `ADZUNA_APP_KEY` | none | Optional; enables live job search |

## Evaluation

`backend/evaluation.py` uploads a small hand-written dataset to LangSmith and scores the current model and prompts against it, so that prompt or model changes can be checked for regressions.

- Chat: whether the assistant used the uploaded document when it should have, and whether the answer is non-empty and on topic.
- Career tools: whether the skill-gap, resume and roadmap outputs contain the fields a client depends on.

To run it, set `LANGSMITH_TRACING=true` and `LANGSMITH_API_KEY` in `.env`, then run `python -m backend.evaluation`. The dataset is small and intended to catch obvious regressions such as empty output, malformed JSON or dropped retrieval. It is not a benchmark.

## Deployment

`render.yaml` defines two Render services: the FastAPI backend, with a health check on `/api/status`, and the static frontend, built from `frontend/` and published from `dist`.

- Set secrets (`GROQ_API_KEY`, `HF_TOKEN`, Firebase credentials) in the Render dashboard.
- Set `NEXT_PUBLIC_API_URL` and the `VITE_FIREBASE_*` variables for the frontend build.
- A scheduled GitHub Actions workflow pings both services to reduce cold starts on the free tier.

## Known Limitations

- **Open CORS.** The backend allows all origins (`allow_origins=["*"]`). Authentication relies on Firebase tokens, but the allowed origins should be restricted before production use.
- **No request-level rate limiting.** Bursty clients reach the LLM provider directly.
- **Provider quotas.** The default Groq provider is subject to per-key rate and token limits. Retries and timeouts absorb transient failures, but sustained load can exhaust the quota and return an `LLMError`. Switch to `LLM_PROVIDER=gemini` or use a higher Groq tier for heavier use.
- **External embedding dependency.** RAG relies on the Hugging Face Inference API. Without a valid `HF_TOKEN`, document-grounded chat and document upload are unavailable; the rest of the application keeps working.
- **Single-writer vector store.** ChromaDB runs as a local persisted store and is not designed for concurrent writes from multiple instances. On a free hosting tier the local index can be lost when the instance is rebuilt.
- **Non-persistent fallback storage.** Without Firebase credentials, user data is held in memory only.
- **Static job fallback.** Without Adzuna credentials, `/api/jobs/search` returns a small bundled dataset instead of live listings.

## Contributing

1. Fork the repository and branch from `main`.
2. Run `python -m pytest`, `ruff check .` and `npm run build` before opening a pull request.
3. Keep formatting consistent with `black` and `ruff` (configuration in `pyproject.toml`).
