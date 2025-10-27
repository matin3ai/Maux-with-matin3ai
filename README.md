
# 🚀 Maux RAG API

Maux provides a lightweight, OpenAI‑compatible Retrieval‑Augmented Generation (RAG) API. 
It pairs an LLM with a vector database (ChromaDB) to find relevant context from your knowledge base
and inject it into prompts—so you get accurate, grounded answers with minimal setup.

## ✨ Why Maux?

- 🚀 **Fast to set up** — minimal configuration, ready to use in minutes
- 📚 **ChromaDB** for persistent, local vector storage
- 🔍 **Accurate retrieval** of relevant chunks for each question
- 🤖 **OpenAI‑compatible** `/v1/chat/completions` endpoint
- 🌊 **Streaming & non‑streaming** responses
- 🔌 **Bring your own model** via OpenAI‑compatible `base_url` + API key

---

## 🧩 Architecture (at a glance)

1. You send a chat request to `/v1/chat/completions` (OpenAI format).
2. The API embeds your query, retrieves top‑k matches from ChromaDB, and builds the system/context prompt.
3. The selected LLM (via OpenAI‑compatible API) generates the final answer.
4. Optional: responses can be streamed as Server‑Sent Events (SSE).

---

## ⚙️ Prerequisites

- Python 3.10+
- An OpenAI‑compatible API (OpenAI, Azure OpenAI, or self‑hosted models that mimic the API)
- ChromaDB (installed via `requirements.txt`)

> **Tip:** If you use a self‑hosted model, set `OPENAI_BASE_URL` and `OPENAI_API_KEY` accordingly.

---

## 🚀 Quick Start

```bash
# 1) Install dependencies
pip install -r requirements.txt

# 2) Configure environment
cp .env.example .env  # or create .env yourself
# then edit keys/values as needed

# 3) Start the server (example command; adjust to your app entrypoint)
uvicorn main:app --reload
```

### Environment Variables

Create a `.env` with values like:

```dotenv
# OpenAI‑compatible settings
OPENAI_API_KEY=sk-...
OPENAI_BASE_URL=https://api.openai.com/v1  # or your compatible endpoint
OPENAI_MODEL=gpt-4o-mini                   # example default

# Retrieval settings
CHROMA_DB_DIR=.chroma                      # persistence directory
RETRIEVAL_TOP_K=4                          # how many chunks to fetch per query
MAX_CHUNK_TOKENS=512                       # optional chunk size control
```

---

## 📥 Ingesting Your Data (ChromaDB)

Use any ingestion script you prefer. A minimal Python example:

```python
import chromadb

client = chromadb.PersistentClient(path=".chroma")
collection = client.get_or_create_collection("docs")

# Each document can have its own metadata
documents = [
    "Your first document text ...",
    "Your second document text ...",
]
metadatas = [
    {"source": "docs/first.txt"},
    {"source": "docs/second.txt"},
]
ids = ["doc1", "doc2"]

collection.add(documents=documents, metadatas=metadatas, ids=ids)
print("✅ Added documents to ChromaDB")
```

> You can repeat ingestion anytime; the retrieval layer will automatically use the latest vectors.

---

## 💬 Chat API (OpenAI‑Compatible)

### Endpoint

```
POST /v1/chat/completions
```

- **Non‑streaming** and **streaming** (SSE) are supported.
- Request/response format mirrors OpenAI’s API to make client integration straightforward.
- Retrieval happens automatically before calling the model.

### Non‑Streaming Example

```bash
curl -X POST http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -d '{
    "model": "gpt-4o-mini",
    "messages": [
      {"role": "user", "content": "What is Maux and how does its RAG work?"}
    ],
    "stream": false
  }'
```

**Response (shape):**

```json
{
  "id": "chatcmpl-...",
  "object": "chat.completion",
  "created": 1730000000,
  "model": "gpt-4o-mini",
  "choices": [{
    "index": 0,
    "message": {"role": "assistant", "content": "..."},
    "finish_reason": "stop"
  }],
  "usage": {"prompt_tokens": 0, "completion_tokens": 0, "total_tokens": 0}
}
```

### Streaming Example (SSE)

```bash
curl -N -X POST http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -d '{
    "model": "gpt-4o-mini",
    "messages": [
      {"role": "user", "content": "Explain RAG briefly."}
    ],
    "stream": true
  }'
```

> You’ll receive `data: ...` chunks until `[DONE]`.

---

## 🔧 Configuration Tips

- **Model switching:** set `OPENAI_BASE_URL` and `OPENAI_API_KEY` to point at any compatible LLM (OpenAI, Azure OpenAI, vLLM, etc.).
- **Retrieval quality:** tune `RETRIEVAL_TOP_K` and chunking to match your corpus size and style.
- **Persistence:** keep `CHROMA_DB_DIR` in a mounted volume (Docker) or a durable path so embeddings survive restarts.

---

## 📚 Project Structure (example)

```
.
├── static/banner.png
├── app/                 # FastAPI / routing / services
├── rag/                 # retrieval + prompt assembly
├── ingestion/           # optional data loaders
├── requirements.txt
├── .env.example
└── README.md
```

*(Your project may differ; adjust paths and commands accordingly.)*

---

## 🧪 Health Check

Add a quick endpoint (optional) so you can verify the server is alive:

```
GET /health
→ {"status":"ok"}
```

---

## 📝 License

Licensed under the **MIT License**.

Copyright (c) 2025 matin3ai

See the full text in the `LICENSE` file below.

---

## 🤝 Contributing

Pull requests are welcome! If you plan a large change, open an issue first to discuss your idea.

---

## 🙏 Acknowledgements

- ChromaDB for local vector storage
- OpenAI‑compatible HTTP APIs for making model swaps painless