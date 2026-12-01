# Architecture

## Overview

Agentic Personal Assistant is a monorepo with two main applications:

- **Client (`client/`)**: React/Vite UI for uploading PDFs and chatting.
- **Server (`server/`)**: Express API that handles ingestion, retrieval, and agent responses.

## Components

### Frontend

- **`client/src/App.jsx`** manages UI state: messages, upload state, loading state, and API calls.
- Uses the Vite dev proxy (`/api` -> backend) to avoid hardcoded backend URLs during development.
- Renders assistant responses as Markdown.

### Backend

- **`server/index.js`** exposes HTTP endpoints:
  - `GET /api/health`
  - `POST /api/chat`
  - `POST /api/ingest`
- **`server/agent.js`** creates a LangChain ReAct agent with:
  - OpenAI `gpt-4o` chat model
  - `MemorySaver` checkpointer for session-scoped memory
  - `search_knowledge_base` tool
- **`server/tools.js`** implements Pinecone similarity search as a LangChain tool.
- **`server/ingest.js`** handles PDF ingestion: load -> split -> embed -> upsert.

## Data Flow

### Ingestion flow

```text
PDF file
  -> POST /api/ingest (multer)
  -> PDFLoader
  -> RecursiveCharacterTextSplitter (1000 chars, 200 overlap)
  -> PineconeEmbeddings (llama-text-embed-v2)
  -> Pinecone index upsert (batched)
```

### Chat flow

```text
User message
  -> POST /api/chat
  -> runAgent(message, sessionId)
  -> Agent decides: answer directly or call tool
  -> search_knowledge_base(query)
  -> Pinecone similaritySearch(query, k=10)
  -> Agent composes grounded answer
  -> Response returned to UI
```

## Design Decisions

- **Agentic RAG**: The model chooses when to retrieve, rather than retrieving on every request.
- **Session memory**: Uses LangGraph `MemorySaver` with `thread_id=sessionId` for per-session context.
- **Lazy vector store init**: The Pinecone store is initialized on first tool use to fail fast on missing env config only when needed.
- **Simple deployment model**: Single Express server and static frontend build; easy to containerize or deploy separately.

## Known Limitations / Future Improvements

- **In-memory checkpointer**: Conversation history is lost on server restart. Consider persistent checkpointer storage for production.
- **No auth/multi-user isolation**: Add authentication and user-scoped document namespaces.
- **No streaming responses**: Add SSE/WebSocket streaming for better chat UX.
- **No ingestion metadata**: Store source filename/page metadata for citations.
- **No automated tests**: Add unit/integration tests for API, agent, and ingestion pipeline.