# GenderWise Chatbot

A RAG (Retrieval-Augmented Generation) chatbot that provides accurate information on gender issues, with a focus on India. Built with FastAPI, PostgreSQL + pgvector, and Sentence Transformers.

## Features

- **RAG Pipeline** — Retrieves relevant document chunks via pgvector semantic search before generating answers, grounding responses in factual data
- **Streaming Chat** — Real-time WebSocket communication with token-by-token streaming from the LLM
- **User Auth** — JWT-based registration/login + Google OAuth sign-on
- **Admin Panel** — Dashboard with analytics, knowledge base management, and curated response editor
- **Batch Ingestion** — CLI tool for bulk-uploading PDFs, DOCX, TXT, CSV, and JSON into the knowledge base

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python 3.10+, FastAPI, Uvicorn |
| Database | PostgreSQL 16+ with pgvector |
| ORM | SQLAlchemy 2.0 |
| LLM | OpenAI API (GPT-4o) |
| Embeddings | Sentence Transformers (all-MiniLM-L6-v2) |
| RAG Framework | LangChain |
| Auth | JWT (python-jose), Passlib, Google OAuth (Authlib) |
| Frontend | Jinja2 Templates, vanilla JS + WebSockets |

## Architecture

```
User <-> WebSocket <-> FastAPI
                         |
                    Check curated responses
                         |
                    Embed query (Sentence Transformers)
                         |
                    Similarity search (pgvector)
                         |
                    Build prompt (query + context + history)
                         |
                    Stream response (OpenAI API)
                         |
                    Persist to PostgreSQL
```

## Setup

### Prerequisites

- Python 3.10+
- PostgreSQL (v12+) with `pgvector` extension
- [uv](https://docs.astral.sh/uv/) (recommended) or pip

### Installation

```bash
git clone https://github.com/AnirudhGupta007/Genderwise-chatbot.git
cd Genderwise-chatbot

# Set up environment
cp .env.example .env
# Edit .env with your database URL, API keys, etc.

# Install dependencies with uv
uv sync

# Or with pip
pip install -r requirements.txt
```

### Database Setup

```sql
-- Connect to PostgreSQL and create the database
CREATE DATABASE chatbot_db;
\c chatbot_db
CREATE EXTENSION IF NOT EXISTS vector;
```

### Run

```bash
# Development
uv run uvicorn main:app --host 0.0.0.0 --port 8000 --reload

# Chat UI:   http://localhost:8000
# Admin:     http://localhost:8000/admin/login
```

### Data Ingestion

```bash
# Via CLI (bulk upload)
uv run python ingest_batch.py -d "/path/to/documents" -u "admin@example.com" --move

# Via admin panel: Admin > Knowledge Base > Upload
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | User registration |
| POST | `/api/auth/token` | Login, returns JWT |
| GET | `/api/auth/login/google` | Google OAuth flow |
| GET/POST | `/api/conversations` | CRUD for conversations |
| WS | `/ws/chat/{conversation_id}` | Real-time chat |
| GET | `/api/health` | Health check |

## License

MIT
