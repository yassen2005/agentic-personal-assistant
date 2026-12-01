# Development Guide

## Local Setup

1. Install dependencies from the repo root:
   ```bash
   npm run install:all
   ```
2. Copy env template:
   ```bash
   cp server/.env.example server/.env
   ```
3. Fill in required keys in `server/.env`.
4. Start dev servers:
   ```bash
   npm run dev
   ```

## Environment Variables

Defined in `server/.env`:

| Variable | Required | Description |
|---|---|---|
| `PORT` | No | Backend port (default `3001`) |
| `OPENAI_API_KEY` | Yes | OpenAI API key for chat model |
| `PINECONE_API_KEY` | Yes | Pinecone API key |
| `PINECONE_INDEX` | Yes | Pinecone index name |
| `LANGSMITH_TRACING` | No | Enable LangSmith tracing (`true`/`false`) |
| `LANGSMITH_ENDPOINT` | No | LangSmith API endpoint |
| `LANGSMITH_API_KEY` | No | LangSmith API key |
| `LANGSMITH_PROJECT` | No | LangSmith project name |

## Common Tasks

### Run linting

From root:

```bash
npm run lint
```

Or individually:

```bash
npm --prefix server run lint
npm --prefix client run lint
```

### Build frontend

```bash
npm --prefix client run build
```

### Change backend port

1. Set `PORT` in `server/.env`.
2. Update `client/vite.config.js` proxy target to match.
3. Restart dev servers.

## Codebase Map

- `server/index.js` - Express app, routes, upload handling, server startup.
- `server/agent.js` - Agent construction, memory, invocation.
- `server/tools.js` - Pinecone retrieval tool used by the agent.
- `server/ingest.js` - PDF ingestion pipeline.
- `client/src/App.jsx` - Main UI and API integration.

## Debugging Tips

- **Agent behavior**: Enable LangSmith tracing and inspect tool calls/runs.
- **Retrieval quality**: Log retrieved chunks and tune `chunkSize`, `chunkOverlap`, or `k`.
- **Upload issues**: Confirm file is PDF and < 25 MB; check server error response.
- **CORS/proxy issues**: Use Vite proxy (`/api`) in dev; avoid hardcoding backend URLs.

## Production Considerations

Before publishing/deploying publicly:

- Add authentication and authorization.
- Add rate limiting and request validation.
- Persist conversation memory (replace in-memory checkpointer).
- Add structured logging and error monitoring.
- Add tests (unit + integration + e2e).
- Store document metadata and support citations/source links.
- Configure CORS for trusted origins only.