# Architecture

This document describes how Career Advisor is structured, how a request moves through the system, where state lives, and which trade-offs the current design makes. For setup, configuration and the API reference, see [`README.md`](README.md).

## 1. System Overview

Career Advisor is a two-tier application. A React single-page application talks to a FastAPI backend over REST. The backend orchestrates an LLM provider, a ChromaDB vector store, Firebase Authentication and Cloud Firestore. The same domain logic is also exposed through a terminal client and a Model Context Protocol (MCP) server, so every interface shares one implementation of the career tools.

```
                  +---------------------------------------------+
                  |   Browser: React 19, TypeScript, Vite SPA   |
                  |   AuthContext | lib/api.ts | lib/firebase   |
                  +----------------------+----------------------+
                                         | REST, Authorization: Bearer <ID token>
                                         v
+----------------------------------------------------------------------------+
|  FastAPI backend (backend/server.py)                                       |
|                                                                            |
|  auth.py ---------> Firebase Admin: verify ID token -> AuthUser            |
|  firestore_db.py -> per-user history, conversations, results               |
|  rag_service.py --> retrieval decision, prompt assembly, answer + sources  |
|  rag_pipeline.py -> PDF load, chunk, embed, Chroma store                   |
|  career_tools.py -> resume analysis, skill gap, roadmap, job search        |
|  resume_pipeline.py -> PDF, DOCX, TXT text extraction                      |
|  llm_providers.py -> LLMProvider interface: Groq, Gemini                   |
|  config.py | errors.py | tracing.py | evaluation.py                        |
+-----------+------------------+------------------+-------------+------------+
            |                  |                  |             |
            v                  v                  v             v
      LLM provider     ChromaDB (local)    Cloud Firestore   Adzuna API
   (Groq or Gemini)  + HF Inference API    (users/{uid})     (or bundled
                       for embeddings                         job dataset)

  Other entry points over the same modules:  main.py (CLI)   mcp_server.py (MCP, stdio)
```

## 2. Components

### 2.1 Backend (`backend/`)

| Module | Responsibility |
|---|---|
| `server.py` | FastAPI application, request and response schemas, route handlers, startup lifecycle, error mapping. |
| `auth.py` | Initialises Firebase Admin, verifies ID tokens, exposes the `get_current_user` dependency, and gates the development-token path. |
| `firestore_db.py` | Per-user persistence: profile, query history, conversations and the latest resume, skill-gap and roadmap results. Falls back to an in-memory store when Firebase is not configured. |
| `rag_service.py` | Conversation orchestration: off-topic check, retrieval decision, context retrieval, prompt assembly and answer generation. |
| `rag_pipeline.py` | PDF validation, chunking, embedding and the Chroma vector store (build, load, query). |
| `career_tools.py` | Resume analysis, skill-gap scoring, roadmap generation and job search. Used by the REST API, the CLI and the MCP server. |
| `resume_pipeline.py` | Text extraction for PDF, DOCX and TXT resumes with size and format validation. |
| `llm_providers.py` | `LLMProvider` abstract interface with `GroqProvider` and `GeminiProvider` implementations, plus the retrieval-decision and career-topic checks. |
| `config.py` | Typed settings loaded from the environment and validated once at startup. |
| `errors.py` | Exception hierarchy, user-safe error messages and `retry_with_backoff`. |
| `tracing.py` | Optional LangSmith tracing. |
| `evaluation.py` | LangSmith evaluation datasets and scorers. |
| `jobs_data.py` | Bundled fallback job dataset. |
| `doctor.py` | Staged preflight diagnostics behind `python app.py doctor`. |
| `main.py` | Interactive terminal client. |
| `mcp_server.py` | MCP server exposing five career tools over stdio. |

### 2.2 Frontend (`frontend/src/`)

| Path | Responsibility |
|---|---|
| `main.tsx`, `App.tsx` | Application entry point and workspace shell. |
| `context/AuthContext.tsx` | Authentication state. Uses Firebase Authentication when configured, and a local development login otherwise. |
| `lib/firebase.ts` | Firebase web SDK initialisation from `VITE_FIREBASE_*` variables. |
| `lib/api.ts` | Typed API client. Attaches the bearer token to every request and reads the base URL from the build-time `NEXT_PUBLIC_API_URL`. |
| `components/` | Workspace views and widgets: chat, career tool cards, markdown renderer, sidebar, header, login screen. |
| `types/index.ts` | Shared TypeScript models for API payloads. |

The frontend is a Vite single-page application. In development, the Vite server proxies `/api` to the backend. In production, it is built to static files and served by a separate Render static service. The backend can also serve `frontend/dist` itself when that directory exists.

## 3. Application Lifecycle

On startup, the FastAPI lifespan hook:

1. Loads and validates settings, and configures logging and optional LangSmith tracing.
2. Creates the configured LLM provider and constructs the `RagService`.
3. Schedules vector store warm-up as a background task. It loads an existing Chroma index, or builds one from the default guide when `AUTO_INDEX_DEFAULT_DOCUMENT=true` and no index exists.

Warm-up runs in the background so the API reports ready immediately and does not wait for embedding calls. Until warm-up finishes, chat runs without document context.

If steps 1 or 2 fail, the process still starts, the failure is logged, and every route that needs the AI service responds with `503` and a configuration hint. `/api/status` stays available for health checks.

## 4. Request Lifecycle

1. The client sends the request with `Authorization: Bearer <Firebase ID token>`.
2. The `get_current_user` dependency verifies the token and produces an `AuthUser`. Routes receive the user ID from this object only, never from the request body.
3. The route handler validates the payload with Pydantic, resolves the shared services and calls the domain module.
4. The handler persists any user-scoped results through `firestore_db`.
5. Errors are mapped at the route boundary:
   - `CareerAdvisorError` subclasses (document, query, off-topic, vector store, LLM, resume and job-search errors) return `400` with a user-safe message.
   - Unexpected exceptions return `500` with a sanitised message from `safe_error_message`, so internals are not exposed.
   - A missing AI service returns `503`.

## 5. Data Flows

### 5.1 Document indexing

```
PDF upload or default guide
   -> validate (type, size)
   -> PyPDFLoader
   -> RecursiveCharacterTextSplitter (CHUNK_SIZE, CHUNK_OVERLAP)
   -> embeddings: sentence-transformers/all-MiniLM-L6-v2 via Hugging Face Inference API
   -> Chroma vector store persisted at CHROMA_PERSIST_DIR
```

### 5.2 Chat turn (`POST /api/chat`)

```
request {query, history, student_profile}
   |
   |-- save the query to the user's history (Firestore)
   |-- off-topic check when STRICT_CAREER_ONLY=true
   |-- LLMProvider.decide_needs_retrieval(query)
   |       |-- yes: Chroma similarity search, drop chunks below RELEVANCE_SCORE_THRESHOLD,
   |       |        keep up to MAX_CONTEXT_DOCS
   |       '-- no:  answer from the conversation alone
   |-- assemble prompt: system instruction + trimmed history + grounded context
   |-- LLMProvider.generate(...)
   |-- save the full conversation for the user (Firestore)
   '-- response {text, used_retrieval, sources[content, page, relevance_score]}
```

Conversation history is supplied by the client on each request and trimmed server-side to `MAX_HISTORY_TURNS`. The server stores the resulting conversation per user so it can be restored through `GET /api/chat/messages`, but it does not read that stored copy to build the prompt.

### 5.3 Career tools

Resume analysis, skill-gap scoring and roadmap generation follow the same shape: validate input, build a structured prompt, call the LLM provider, parse and normalise the structured output, and save the latest result for the user. `GET /api/user-data/latest` returns the saved results so the frontend can restore state after a reload.

Job search queries Adzuna when `ADZUNA_APP_ID` and `ADZUNA_APP_KEY` are set, and otherwise filters the bundled dataset.

## 6. State and Storage

| Store | Scope | Contents | Notes |
|---|---|---|---|
| Cloud Firestore, `users/{uid}` | Per user | Profile, query history, conversations, latest resume, skill-gap and roadmap results | Access limited to the owner by `firestore.rules`, with default deny. |
| In-memory store | Per user, per process | Same shape as Firestore | Used only when Firebase credentials are absent. Data is lost on restart. |
| ChromaDB at `CHROMA_PERSIST_DIR` | Process-wide | Embedded chunks of the active reference document | See the limitations in section 9. |
| Browser | Per device | Firebase session, or the local development login | Used for authentication state only. |

## 7. Security Model

- **Identity:** the backend verifies Firebase ID tokens and derives the user ID from the verified token. Every route except `/api/status` requires it.
- **Isolation:** user data is namespaced by user ID in code and restricted by Firestore rules. `tests/test_auth_isolation.py` covers this behaviour.
- **Development auth:** the frontend can create a local development identity when Firebase is not configured. The backend accepts such tokens only when `ENABLE_DEV_AUTH=true` and Firebase Admin is not active, so they cannot be used against a production configuration.
- **Secrets:** all credentials come from environment variables. Production secrets are set in the hosting dashboard and never committed.
- **Errors:** user-facing error messages are sanitised, and provider failures do not leak raw responses.
- **Input limits:** file size limits (`MAX_UPLOAD_SIZE_MB`, `MAX_RESUME_SIZE_MB`), a query length limit (`MAX_QUERY_LENGTH`), and file type checks on uploads.

## 8. Reliability and Observability

- **Resilience:** LLM calls use a request timeout (`LLM_REQUEST_TIMEOUT_SECONDS`) and bounded retries with exponential backoff (`LLM_MAX_RETRIES`) for transient failures. Non-transient errors fail fast with a clear message.
- **Degradation:** missing Firebase credentials fall back to in-memory storage, missing Adzuna credentials fall back to the bundled job dataset, and a missing `HF_TOKEN` disables only the RAG features.
- **Fail-fast configuration:** invalid or missing required settings stop startup with an actionable message.
- **Diagnostics:** `python app.py doctor` checks configuration, the LLM call, embeddings, Chroma, an end-to-end RAG answer and job search, and exits non-zero on failure.
- **Tracing and evaluation:** with `LANGSMITH_TRACING=true`, provider and pipeline calls are traced, and `backend/evaluation.py` scores a small hand-written dataset for regressions. It is a regression check, not a benchmark.
- **Tests:** 115 pytest tests cover configuration, errors and retries, LLM providers, the RAG pipeline and service, resume parsing, career tools, the MCP server, tracing, the REST server and auth isolation.

## 9. Constraints and Trade-offs

These are the current limits of the design, with the direction to address each.

| Constraint | Impact | Direction |
|---|---|---|
| The vector store is process-wide. An uploaded reference PDF replaces the active knowledge base for every user of the instance. | Users can affect each other's retrieval context, so document upload is not isolated per user. | Namespace collections per user, or restrict document upload to an administrator role. |
| CORS allows all origins. | Authentication still protects data, but any web origin can call the API with a valid token. | Restrict `allow_origins` to the deployed frontend origins. |
| No request-level rate limiting. | A single client can drive unbounded LLM usage. | Add per-user and per-IP limits at the API layer. |
| Local ChromaDB. | Not suited to multiple writer instances, and the index can be lost when a free-tier instance is rebuilt. | Move to a managed or client-server vector database. |
| Embeddings depend on the Hugging Face Inference API. | Indexing and retrieval need network access and a valid token. | Support a local embedding model as an alternative backend. |
| Single provider call per request, with no streaming. | Responses arrive only when generation completes. | Stream tokens to the client. |
| Free-tier hosting. | Cold starts after idle periods. | A keep-alive workflow pings both services today; a paid tier removes the need. |

## 10. Deployment Topology

`render.yaml` defines two services:

- `career-advisor-api`: the FastAPI backend (`uvicorn backend.server:app`), with a health check on `/api/status`.
- `career-advisor-web`: the static frontend, built with `npm run build` in `frontend/` and published from `dist`, with a rewrite rule that sends all paths to `index.html`.

A scheduled GitHub Actions workflow calls both services every ten minutes to reduce cold starts.

## 11. Repository Layout

```
career-advisor/
├── backend/             Python package: server, auth, RAG, tools, CLI, MCP
│   └── requirements.txt
├── frontend/            React and Vite application
│   └── src/             components, context, lib, types
├── tests/               Backend unit and integration tests
├── scripts/             Utility scripts
├── .github/workflows/   Keep-alive workflow
├── app.py               Project runner (api, cli, mcp, install, setup, status, doctor)
├── firestore.rules      Firestore security rules
├── render.yaml          Render deployment blueprint
├── pyproject.toml       Project, pytest, ruff and black configuration
└── .env.example
```
