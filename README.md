# Agentic Personal Assistant

A full-stack **agentic RAG** (Retrieval-Augmented Generation) app for chatting with your PDF documents. Upload PDFs, ingest them into a vector database, and ask questions through an AI agent that decides when to search your knowledge base.

## Features

- **PDF ingestion** - Upload PDF files, split them into chunks, embed them, and store them in Pinecone.
- **Agentic chat** - A LangChain ReAct agent uses tool calling to search your knowledge base when needed.
- **Conversation memory** - Session-based memory keeps context across messages in a chat thread.
- **Modern UI** - React chat interface with PDF upload, markdown responses, and loading states.
- **Observability-ready** - Optional LangSmith tracing for debugging agent/tool behavior.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite, React Markdown |
| Backend | Node.js, Express, Multer |
| AI / Agent | LangChain, OpenAI `gpt-4o`, LangGraph memory |
| Vector DB | Pinecone + `llama-text-embed-v2` embeddings |
| Observability | LangSmith (optional) |

## Project Structure

```text
agentic-personal-assistant/
├── client/                 # React + Vite frontend
│   ├── src/
│   │   ├── App.jsx         # Chat UI and upload logic
│   │   ├── App.css         # App styles
│   │   ├── index.css       # Global styles
│   │   └── main.jsx        # React entry point
│   ├── index.html
│   └── package.json
├── server/                 # Express backend
│   ├── agent.js            # LangChain agent + memory
│   ├── index.js            # API routes and server bootstrap
│   ├── ingest.js           # PDF loading, chunking, embedding, upsert
│   ├── tools.js            # Knowledge-base search tool
│   ├── .env.example        # Server environment template
│   └── package.json
├── docs/                   # Project documentation
├── .gitignore
├── LICENSE
├── package.json            # Root scripts
└── README.md
```

## How It Works

### 1. Document ingestion

1. The user selects a PDF in the frontend.
2. The client sends it to `POST /api/ingest` as multipart form data.
3. The server loads the PDF, splits text into chunks, generates embeddings, and upserts them into Pinecone.

### 2. Agentic chat

1. The user sends a message to `POST /api/chat`.
2. The LangChain agent receives the message with session-scoped memory.
3. The agent decides whether to call the `search_knowledge_base` tool.
4. If needed, the tool performs similarity search in Pinecone and returns relevant chunks.
5. The agent generates a grounded response and returns it to the UI.

## Prerequisites

- **Node.js** 18+ (recommended: latest LTS)
- **npm**
- **OpenAI API key**
- **Pinecone account** with an index created
- **LangSmith account** (optional, for tracing)

> **Important:** The Pinecone index embedding configuration must be compatible with the embedding model used by this project: `llama-text-embed-v2`.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/yassen2005/agentic-personal-assistant.git
cd agentic-personal-assistant
```

### 2. Install dependencies

Install everything from the repository root:

```bash
npm run install:all
```

### 3. Configure environment variables

Create a server env file from the example:

```bash
cp server/.env.example server/.env
```

On Windows PowerShell:

```powershell
Copy-Item server/.env.example server/.env
```

Fill in `server/.env`:

```env
# Server
PORT=3001

# OpenAI
OPENAI_API_KEY=your_openai_api_key

# Pinecone
PINECONE_API_KEY=your_pinecone_api_key
PINECONE_INDEX=your_pinecone_index_name

# LangSmith (optional - for tracing/observability)
LANGSMITH_TRACING=true
LANGSMITH_ENDPOINT=https://api.smith.langchain.com
LANGSMITH_API_KEY=your_langsmith_api_key
LANGSMITH_PROJECT=agentic-personal-assistant
```

### 4. Run the app

Start both client and server from the root:

```bash
npm run dev
```

- Frontend: `http://localhost:5173`
- Backend: `http://localhost:3001`

You can also run services separately:

```bash
npm run dev:server
npm run dev:client
```

## Available Scripts

### Root

| Command | Description |
|---|---|
| `npm run install:all` | Install root, server, and client dependencies |
| `npm run dev` | Run client and server concurrently |
| `npm run dev:server` | Run only the backend |
| `npm run dev:client` | Run only the frontend |
| `npm run lint` | Run lint/format fixes for server and client |

### Server (`server/`)

| Command | Description |
|---|---|
| `npm run dev` | Start server in watch mode |
| `npm run start` | Start server |
| `npm run lint` | Lint server code |
| `npm run format` | Format server code |

### Client (`client/`)

| Command | Description |
|---|---|
| `npm run dev` | Start Vite dev server |
| `npm run build` | Build production frontend |
| `npm run preview` | Preview production build |
| `npm run lint` | Lint client code |

## API Reference

### `GET /api/health`

Health check endpoint.

**Response**

```json
{
  "status": "ok"
}
```

### `POST /api/chat`

Send a chat message to the agent.

**Request body**

```json
{
  "message": "What does the uploaded document say about X?",
  "sessionId": "optional-session-id"
}
```

**Response**

```json
{
  "answer": "..."
}
```

### `POST /api/ingest`

Upload and ingest a PDF document.

- **Content-Type:** `multipart/form-data`
- **Field:** `file` (PDF)

**Response**

```json
{
  "ok": true
}
```

## Configuration Notes

- **Port:** The backend defaults to `3001`. Override with `PORT` in `server/.env`.
- **CORS:** The server currently enables CORS for local development.
- **Uploads:** Only PDF files are accepted; max upload size is 25 MB.
- **Memory:** Chat memory is in-process via `MemorySaver`. Restarting the server clears conversation memory.
- **Embeddings:** Ingestion and retrieval both use `llama-text-embed-v2`. Keep them aligned.

## Troubleshooting

### `Missing PINECONE_API_KEY` / `Missing PINECONE_INDEX`
Make sure `server/.env` exists and contains valid Pinecone credentials.

### Chat returns errors or empty answers
- Confirm `OPENAI_API_KEY` is valid.
- Confirm the server is running and reachable.
- Check server logs for agent/tool errors.

### Upload fails
- Ensure the file is a PDF.
- Ensure the file is under 25 MB.
- Confirm Pinecone index exists and is configured for the embedding model used.

### Frontend cannot reach backend
- Start both apps with `npm run dev`.
- Check that Vite proxy targets the same port as the backend (`3001` by default).

## Documentation

Additional docs are available in [`docs/`](./docs):

- [Architecture](./docs/architecture.md)
- [API](./docs/api.md)
- [Development](./docs/development.md)

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](./CONTRIBUTING.md) before opening a pull request.

## License

This project is licensed under the [MIT License](./LICENSE).
