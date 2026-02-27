# Forge Application Template

A production-ready Copier template for full-stack applications with:

- **Backend:** FastAPI + async SQLAlchemy + PostgreSQL + Redis
- **Frontend:** Next.js 16 + React 19 + Tailwind CSS + shadcn/ui
- **Auth:** JWT with RBAC, brute-force protection, token revocation
- **Infrastructure:** Docker Compose, nginx reverse proxy, Alembic migrations
- **Quality:** Strict MyPy + Pyright, Ruff, pytest, Playwright E2E
- **AI-assisted dev:** 18+ Claude Code slash commands

## Quickstart

```bash
# Install Copier
pip install copier

# Generate a new project
copier copy https://github.com/your-org/forge-template my-project

# Start developing
cd my-project
make db          # Start PostgreSQL + Redis
make db-migrate  # Run migrations
make dev         # Start backend + frontend
```

## Template Options

| Option | Default | Description |
|--------|---------|-------------|
| `project_name` | (required) | Project name (lowercase, hyphens ok) |
| `project_description` | "A full-stack application..." | One-line description |
| `auth_roles` | "admin,editor,viewer" | Comma-separated RBAC roles |
| `primary_locale` | "en" | Primary i18n locale |
| `include_ai` | true | AI layer (protocols, provider registry, chat API) |
| `include_knowledge` | true | RAG pipeline (pgvector, document processing) |
| `include_streaming` | true | WebSocket streaming (Pub/Sub, live updates) |
| `include_sentry` | false | Sentry/GlitchTip error tracking |
| `backend_port` | 8123 | Backend API port |
| `frontend_port` | 3000 | Frontend dev server port |

## Architecture

The template follows **Vertical Slice Architecture** where each feature owns its full stack:

```
app/{feature}/
├── models.py       # SQLAlchemy models
├── schemas.py      # Pydantic request/response schemas
├── repository.py   # Database operations
├── service.py      # Business logic
├── exceptions.py   # Feature-specific errors
├── routes.py       # FastAPI endpoints
└── tests/          # Unit tests
```

### Optional Modules

- **AI Layer** (`app/ai/`): Protocol interfaces for any LLM/embedding provider. Reference implementation using raw httpx for OpenAI-compatible APIs. Users can swap in Pydantic AI, LangChain, CrewAI, or raw SDK calls.

- **Knowledge/RAG** (`app/knowledge/`): Document upload, text extraction, chunking, embedding (via Protocol), pgvector storage, hybrid search (vector + fulltext + RRF fusion), reranking (via Protocol).

- **Streaming** (`app/streaming/`): WebSocket connection manager, Redis Pub/Sub subscriber, JWT auth on WebSocket, per-client filtering, heartbeat keepalive.

## Updating

Projects generated from this template can receive upstream improvements:

```bash
copier update
```

## License

MIT
