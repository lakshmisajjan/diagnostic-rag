# Diagnostic RAG Assistant

A production-ready Retrieval-Augmented Generation (RAG) application for recommending diagnostic tests and health packages from uploaded prescriptions.

## Tech Stack

- FastAPI
- Streamlit
- EasyOCR
- OpenAI GPT-4o-mini
- OpenAI text-embedding-3-small
- Qdrant
- PostgreSQL
- Hybrid Search
- CrossEncoder Reranker
- Docker

## Setup

Clone the repository:

```bash
git clone <repository-url>
cd diagnostic-rag
```

Copy the environment template:

```bash
cp .env.example .env
```

Start all services:

```bash
docker compose up --build
```

Backend:

```
http://localhost:8000
```

Swagger UI:

```
http://localhost:8000/docs
```

Streamlit:

```
http://localhost:8501

```








Diagnostic-RAG/
│
├── app/
│   │
│   ├── api/
│   │      routes.py
│   │
│   ├── config/
│   │      settings.py
│   │
│   ├── core/
│   │      logger.py
│   │      exceptions.py
│   │
│   ├── data/
│   │      packages.csv
│   │      tests.csv
│   │      synonyms.json
│   │
│   ├── loaders/
│   │      csv_loader.py
│   │      pdf_loader.py
│   │
│   ├── preprocessing/
│   │      chunking.py
│   │      metadata.py
│   │
│   ├── embeddings/
│   │      embedding_model.py
│   │
│   ├── vectordb/
│   │      chroma_db.py
│   │
│   ├── retrieval/
│   │      hybrid_search.py
│   │      bm25.py
│   │      reranker.py
│   │
│   ├── ocr/
│   │      ocr_engine.py
│   │
│   ├── parser/
│   │      prescription_parser.py
│   │
│   ├── recommendation/
│   │      test_mapper.py
│   │      package_selector.py
│   │      recommendation.py
│   │
│   ├── llm/
│   │      prompts.py
│   │      groq_client.py
│   │
│   ├── schemas/
│   │      request.py
│   │      response.py
│   │
│   ├── utils/
│   │      helpers.py
│   │
│   └── main.py
│
├── vector_store/
│
├── uploads/
│
├── tests/
│
├── notebooks/
│
├── scripts/
│      ingest.py
│
├── .env
├── requirements.txt
└── README.md