# API Reference

Base URL (local development): `http://localhost:3001`

## Health

### `GET /api/health`

Checks whether the server is running.

**Response `200`**

```json
{
  "status": "ok"
}
```

## Chat

### `POST /api/chat`

Sends a user message to the agent and returns the assistant response.

**Headers**

- `Content-Type: application/json`

**Body**

```json
{
  "message": "Summarize the uploaded document",
  "sessionId": "optional-session-id"
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `message` | string | Yes | User message/question |
| `sessionId` | string | No | Session/thread ID for conversation memory. Defaults to `default` on server. |

**Response `200`**

```json
{
  "answer": "..."
}
```

**Error responses**

- `400` - missing `message`
- `500` - agent/tool/model/runtime error

```json
{
  "error": "Message required"
}
```

## Ingestion

### `POST /api/ingest`

Uploads a PDF and ingests it into the Pinecone knowledge base.

**Headers**

- `Content-Type: multipart/form-data`

**Form fields**

| Field | Type | Required | Description |
|---|---|---|---|
| `file` | file | Yes | PDF file to ingest (max 25 MB) |

**Response `200`**

```json
{
  "ok": true
}
```

**Error responses**

- `400` - missing file or invalid file type
- `500` - ingestion/parsing/embedding/vector DB error

```json
{
  "error": "Missing PDF file"
}
```

## Example cURL Commands

### Health

```bash
curl http://localhost:3001/api/health
```

### Chat

```bash
curl -X POST http://localhost:3001/api/chat \
  -H "Content-Type: application/json" \
  -d "{\"message\":\"What is this document about?\",\"sessionId\":\"demo\"}"
```

### Ingest

```bash
curl -X POST http://localhost:3001/api/ingest \
  -F "file=@./my-document.pdf"
```