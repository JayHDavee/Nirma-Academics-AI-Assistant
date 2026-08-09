# Nirma-Academics-AI-Assistant

A simple RAG-based academic assistant for Nirma University.

## What it does

The project crawls university information with Firecrawl, cleans and chunks the content, creates embeddings with Ollama, stores them in FAISS, retrieves relevant chunks for a question, and uses a local Ollama LLM to generate a grounded answer through a FastAPI API.

## Stack

- Python
- FastAPI
- Firecrawl
- FAISS
- Ollama
- NumPy
- Pydantic

## RAG flow

`Nirma website -> Firecrawl -> Markdown -> chunks -> Ollama embeddings -> FAISS -> retrieval -> Ollama LLM -> answer`

## Requirements

- Python 3.10+
- Ollama installed and running
- A local chat model
- A local embedding model
- Firecrawl API key for ingestion

Recommended models:

```powershell
ollama pull gemma3:4b
ollama pull embeddinggemma
```

## Installation

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
```

Edit `.env` and add your Firecrawl key.

Set the university URLs you want to crawl in `FIRECRAWL_START_URLS`.

## Build the knowledge base

```powershell
python scripts/ingest.py
```

This generates:

- `data/documents/` - crawled documents
- `data/index/faiss.index` - FAISS index
- `data/index/metadata.json` - chunk metadata

These generated files are ignored by Git and can be regenerated.

## Run

```powershell
uvicorn app.main:app --reload
```

API docs:

`http://127.0.0.1:8000/docs`

## API

### GET `/health`

Returns the service status.

### POST `/ask`

Request:

```json
{
  "question": "What academic programs are offered?",
  "top_k": 5
}
```

Response contains the generated answer and the retrieved source pages.

## Important

Do not commit `.env` or API keys. Use `.env.example` as the public configuration template.

The assistant is designed to answer from retrieved context and say when the knowledge base does not contain enough information rather than inventing university-specific facts.
