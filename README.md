# Rahul's Local PDF RAG Agent

Zero-API-cost, event-driven local PDF RAG workflow on Apple Silicon (**M1 MacBook Air**), built with **Inngest**, **Qdrant** (Docker), **LlamaIndex**, **Ollama** (`nomic-embed-text` + `llama3.2`), and **Streamlit**.

## Architecture at a Glance

* **Streamlit (`app/ui.py`)**: Upload UI, query box, run-status polling, and expandable retrieved-chunk citations.
* **Inngest + FastAPI (`app/rag_pipeline.py`)**: Durable background orchestration with step traces, retries, concurrency limits, throttling, and rate limits.
* **Qdrant (Docker)**: Persistent local vector store with **SHA-256 PDF deduplication** (`doc_hash` metadata filter) so re-uploading the same file skips re-embedding.
* **Ollama**: Local embeddings (`nomic-embed-text`) and generation (`llama3.2`) with zero external API spend.

## Quick Start

```bash
ollama pull nomic-embed-text llama3.2
./start.sh
```

* **Streamlit UI**: `http://localhost:8501`
* **Inngest Dev UI**: `http://127.0.0.1:8288`
* **Qdrant REST / Dashboard**: `http://localhost:6333` (`http://localhost:6333/dashboard`)

## Screenshots (Optional `assets/` Folder)

* `assets/streamlit-rag.png` — Answer + retrieved chunks with scores
* `assets/inngest-traces.png` — `ingest-pdf` (`skipped_duplicate`) and `query-pdf` traces
* `assets/qdrant-collection.png` — `pdf_rag_local` collection overview
