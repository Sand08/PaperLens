# PaperLens

**A grounded PDF assistant for academic documents (e.g. module handbooks): upload a PDF, index it, ask questions answered only from its content, and extract structured course metadata, with every step traced in Langfuse.**

PaperLens is a Retrieval-Augmented Generation (RAG) app built with Streamlit, LangChain, Qdrant and Together AI. It extracts text from PDFs (including OCR on embedded images), splits it into chunks, embeds them, stores them in a vector database and answers questions using only the retrieved passages.

## Features

- **PDF ingestion with OCR:** native text via PyPDF, plus Tesseract OCR (English and German) on images embedded in the PDF
- **Chunking:** recursive character splitting, 1,000-character chunks with 200-character overlap
- **Embeddings:** local `all-MiniLM-L6-v2` (Sentence-Transformers) by default; a model registry also supports Together AI and OpenAI embeddings
- **Vector search:** Qdrant, with an automatic **FAISS fallback** when Qdrant is unavailable
- **Retrieval + answering:** top-5 similarity search, then an LLM answers from the retrieved context only and says so when the context is insufficient. Three prompt styles (general, academic, step-by-step reasoning); models selectable in the UI, served via Together AI
- **Metadata extraction:** a separate workflow extracts structured course metadata as JSON (module name, ECTS credits, instructors, course duration and more), with retries on API errors
- **Observability:** Langfuse traces for indexing and question answering (latency, inputs/outputs, step-level spans)
- **User feedback:** thumbs up/down and editable answers in the chat, stored with each response

## Architecture

```mermaid
flowchart LR
    A[PDF upload] --> B[Extract text<br/>PyPDF + Tesseract OCR]
    B --> C[Chunk<br/>1000 chars / 200 overlap]
    C --> D[Embed<br/>all-MiniLM-L6-v2]
    D --> E[(Qdrant<br/>FAISS fallback)]
    Q[User question] --> R[Retrieve top-5]
    E --> R
    R --> L[LLM via Together AI]
    L --> ANS[Grounded answer]
    B -.-> M[Metadata workflow<br/>JSON extraction]
    subgraph Langfuse tracing
    B & C & D & R & L
    end
```

## Project structure

```
app.py                      # Streamlit UI: upload, model selection, indexing, chat, feedback
backend/
├── ingestion/
│   ├── extractor.py        # PDF text + OCR on embedded images
│   └── chunker.py          # recursive text splitting
├── embeddings/
│   ├── embedder.py         # Sentence-Transformers wrapper (LangChain Embeddings)
│   └── model_registry.py   # switch between local, Together and OpenAI embeddings
├── vector_store/
│   ├── qdrant_store.py     # Qdrant store + retriever, falls back to FAISS
│   └── faiss_fallback.py   # local FAISS index
├── llm/
│   ├── rag_chain.py        # retrieval-augmented answering
│   └── metadata_chain.py   # structured metadata extraction prompt
├── graphs/
│   ├── rag_graph.py        # retrieve-and-answer workflow
│   ├── metadata_graph.py   # metadata workflow with retries
│   └── monitor.py          # Langfuse tracing helpers
└── utils.py
config/
├── docker-compose.qdrant.yml   # local Qdrant
├── qdrant.yaml
└── env.example                 # environment variables template
.devcontainer/devcontainer.json # GitHub Codespaces / VS Code dev container
packages.txt                    # system packages (Tesseract OCR)
```

## Tech stack

Python · Streamlit · LangChain · Sentence-Transformers · Qdrant · FAISS · Together AI · Langfuse · Tesseract OCR · PyMuPDF · Docker

## Getting started

### 1. Requirements
- Python 3.11
- Docker (for local Qdrant)
- Tesseract OCR (`brew install tesseract tesseract-lang` on macOS, or see `packages.txt` for Debian/Ubuntu)
- A [Together AI](https://www.together.ai/) API key; optionally a [Langfuse](https://langfuse.com/) project for tracing

### 2. Install

```bash
git clone https://github.com/Sand08/PaperLens.git
cd PaperLens
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

### 3. Configure

```bash
cp config/env.example .env
# then edit .env and add your own keys
```

| Variable | Purpose |
|---|---|
| `TOGETHER_API_KEY` | LLM (and optional embedding) calls |
| `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`, `LANGFUSE_HOST` | Tracing (optional) |
| `QDRANT_URL`, `QDRANT_API_KEY` | Vector database (defaults to local Qdrant) |

Never commit `.env`; it is in `.gitignore`.

### 4. Run

```bash
docker compose -f config/docker-compose.qdrant.yml up -d   # start Qdrant
streamlit run app.py
```

Open http://localhost:8501, upload a PDF, click **Run indexing & extraction**, then ask questions in the chat. If Qdrant isn't running, PaperLens falls back to a local FAISS index.

## Possible next steps

- Retrieval evaluation (e.g. Ragas) on a set of reference questions
- Hybrid (keyword + vector) search and reranking
- Page-level citations in answers

## Author

**Sandeep Sharma**, data and AI engineer based in Freiburg, Germany. [LinkedIn](https://www.linkedin.com/in/sandeep-sharma-75b3aa14b) · [GitHub](https://github.com/Sand08)
