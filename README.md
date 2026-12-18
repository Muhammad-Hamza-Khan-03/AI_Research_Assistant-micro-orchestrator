# AI Research Assistant: FastAPI, LangChain and LangGraph service for web research and RAG-style analysis

A Python backend with two AI endpoints. `POST /chain/research` searches the web for a topic with Tavily, asks GPT-4o-mini for a summary and tags, and stores the result across PostgreSQL (metadata), Amazon S3 (raw search text), MongoDB (OpenAI embeddings) and Redis (cache). `POST /graph/analyze` takes any text, embeds it, finds the most similar stored research, and uses a LangGraph workflow to compare the two and report insights, contradictions and gaps. It is a prototype for learning how one AI service coordinates several data stores.

**Topics:** generative AI · LLM · retrieval-augmented generation · RAG · LangChain · LangGraph · OpenAI API · GPT-4o-mini · embeddings · semantic search · FastAPI · PostgreSQL · SQLAlchemy · MongoDB · Redis · Amazon S3 · boto3 · Tavily · Python backend

## What it does

**Research** (`POST /chain/research`, body `{"topic": "..."}`)

1. Returns the cached answer if the same topic was asked in the last hour (Redis).
2. Searches Tavily for 5 results (falls back to dummy results when no key is set).
3. Summarises them with GPT-4o-mini (temperature 0.2) into JSON: a summary and 5 to 10 tags.
4. Saves topic, summary and tags in PostgreSQL, uploads the raw results to S3, and stores an embedding of the summary in MongoDB.

**Analyze** (`POST /graph/analyze`, body `{"text": "..."}`) runs a LangGraph `StateGraph`:

`validate → normalise → embed (text-embedding-3-large) → retrieve top 5 similar research → synthesise with GPT-4o-mini (temperature 0)`

## Architecture

```mermaid
flowchart LR
  client["HTTP client"] --> api["FastAPI"]
  subgraph R["POST /chain/research (LangChain)"]
    c1{"Redis cache?"} -->|miss| tav["Tavily search"] --> sum["GPT-4o-mini<br/>summary + tags"]
  end
  subgraph A["POST /graph/analyze (LangGraph)"]
    v["validate"] --> n["normalise"] --> e["embed<br/>text-embedding-3-large"] --> ret["retrieve top 5<br/>cosine similarity"] --> syn["GPT-4o-mini<br/>insights, contradictions, gaps"]
  end
  api --> R
  api --> A
  sum --> pg[("PostgreSQL<br/>topic, summary, tags")]
  sum --> s3[("Amazon S3<br/>raw search text")]
  sum --> mg[("MongoDB<br/>embeddings")]
  sum --> rd[("Redis")]
  ret --> mg
  ret --> pg
```

Why four stores: PostgreSQL holds structured records you query by ID or date; S3 holds large raw text cheaply; MongoDB holds variable-length vectors next to their metadata; Redis returns repeated answers without paying for another LLM call.

## Tech stack

| Area | Tools |
|---|---|
| API | Python 3.12, FastAPI, Pydantic, Uvicorn |
| LLM orchestration | LangChain (prompt templates, `ChatOpenAI`), LangGraph (`StateGraph`) |
| Models | OpenAI GPT-4o-mini, OpenAI `text-embedding-3-large` |
| Search | Tavily API |
| Storage | PostgreSQL with SQLAlchemy, MongoDB with PyMongo, Redis, Amazon S3 with boto3 |
| Packaging | uv (`uv.lock`) or pip |

## Run it locally

You need PostgreSQL, MongoDB and Redis running, an S3 bucket, and OpenAI and Tavily keys.

```bash
git clone https://github.com/Muhammad-Hamza-Khan-03/AI_Research_Assistant-micro-orchestrator.git
cd AI_Research_Assistant-micro-orchestrator
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

Create `.env`:

```
POSTGRES_URI=postgresql://user:pass@localhost:5432/research
MONGO_URI=mongodb://localhost:27017
MONGO_DB_NAME=research_db
REDIS_URI=redis://localhost:6379/0
OPENAI_API_KEY=...
TAVILY_API_KEY=...
AWS_ACCESS_KEY=...
AWS_SECRET_KEY=...
AWS_S3_BUCKET=...
```

```bash
python init_db.py               # create tables and collections
uvicorn main:app --reload       # docs at http://127.0.0.1:8000/docs
```

`test/database_test/` has small scripts to check each connection on its own.

## Known issues and next steps

- **`/graph/analyze` route bug:** the service returns a dictionary but the router reads it with attribute access (`result.insights`), so the endpoint fails until the router uses `result["insights"]`.
- **Similarity search is a full scan in Python.** Every analyze call loads all embeddings from MongoDB and computes cosine similarity in a loop. Fine for hundreds of records; for more, use MongoDB Atlas Vector Search, pgvector or a vector database.
- **Embedding mismatch risk:** research embeddings and query embeddings must use the same model; vectors of different lengths are skipped silently.
- **LLM JSON parsing** falls back to raw text on failure; structured output (`with_structured_output`) would be safer.
- CORS allows all origins. No automated tests or CI.

## Project layout

```
main.py                       FastAPI app and routers
routers/                      research, analyze
services/research_service.py  search → summarise → store
services/analyze_service.py   LangGraph nodes and graph
tools/                        Tavily search, OpenAI embeddings, retrieval, Redis cache, S3 upload
models/                       SQLAlchemy and embedding models
schemas/                      Pydantic request and response models
config.py, dependency.py      settings and database sessions
init_db.py                    create tables and collections
```

## What this project shows

- Building LLM features behind a typed REST API.
- Using LangChain for a single chain and LangGraph for a multi-step workflow.
- Choosing storage by data shape: relational, object, document and cache.
- A simple retrieval step for RAG, and where it stops scaling.

## Author

Muhammad Hamza Khan, Full-Stack AI Engineer, Lahore, Pakistan · [Portfolio](https://muhammadhamzakhan.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/muhammadhamzakhan/) · [GitHub](https://github.com/Muhammad-Hamza-Khan-03)
