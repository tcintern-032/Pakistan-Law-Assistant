# Pakistan-Law-Assistant
A RAG-based legal information chatbot that answers questions using
Pakistani legal documents (Constitution, Pakistan Penal Code, Contract
Act, PECA/cybercrime law). Built with **LangChain + ChromaDB + FastAPI**,
with a themed vanilla-JS frontend, deployable to **Vercel**.

> **Educational project.** Answers are grounded only in the documents
> you index and are not a substitute for professional legal advice.

## How it works (the pipeline)

```
documents/*.txt,*.pdf
        |  1. Load        (backend/rag/loader.py)
        v
   raw Documents
        |  2. Split        (backend/rag/splitter.py)
        v
   text chunks + metadata
        |  3. Embed        (backend/rag/embeddings.py)
        v
   vectors
        |  4. Store        (backend/rag/vectorstore.py -> Chroma)
        v
   backend/chroma_db/
        |  5. Retrieve     (backend/rag/retriever.py)
        v
   top-k relevant chunks  ---6. Send to LLM with context--->  backend/rag/chain.py
                                                                     |
                                                          7 & 8. grounded answer
                                                              + cited sources
                                                                     |
                                                        FastAPI /ask (backend/main.py)
                                                                     |
                                                          frontend/ (chat UI)
```

## Project structure

```
backend/
  main.py            FastAPI app (/health, /ask)
  ingest.py           CLI: build the vector store from documents/
  config.py            env-driven settings
  rag/
    loader.py          Step 1: LangChain document loaders (.txt/.pdf)
    splitter.py         Step 2: RecursiveCharacterTextSplitter
    embeddings.py        Step 3: embedding model factory
    vectorstore.py        Step 4: build/load Chroma
    retriever.py            Step 5: LangChain retriever
    prompts.py                grounded-answer system prompt
    chain.py                  Steps 6-8: retrieve -> LLM -> answer+sources
documents/            sample legal source files (SEE documents/README.md)
frontend/             chat UI (index.html, style.css, script.js)
index.py              Vercel ASGI entry point
vercel.json           Vercel routing/build config
requirements.txt
.env.example
```

## Local setup

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env
# edit .env and set OPENAI_API_KEY

# 1) build the vector index from documents/
python -m backend.ingest

# 2) run the API
uvicorn backend.main:app --reload --port 8000
```

Open `frontend/index.html` directly in a browser (or serve it with
`python -m http.server` from inside `frontend/`), and set:

```html
<script>window.API_BASE = "http://localhost:8000";</script>
```

above the `<script src="script.js">` tag if the frontend and backend
run on different ports locally.

## API

### `POST /ask`

```json
{ "question": "What is the punishment for theft under the Pakistan Penal Code?" }
```

Response:

```json
{
  "answer": "According to the Pakistan Penal Code (Source: pakistan_penal_code_excerpt.txt), theft is punishable with imprisonment up to three years, a fine, or both. ...\n\nDisclaimer: ...",
  "sources": [
    { "source": "pakistan_penal_code_excerpt.txt", "chunk_id": 4, "excerpt": "Section 379 - Punishment for theft: ..." }
  ],
  "disclaimer": "..."
}
```

### `GET /health`

Returns whether the vector index loaded successfully.

## Adding real legal documents

The four files in `documents/` are short **original study-note
summaries**, not official statute text -- see `documents/README.md`.
Replace them with properly sourced legal texts, then re-run
`python -m backend.ingest`.

## Deploying to Vercel

See [`VERCEL_DEPLOYMENT.md`](./VERCEL_DEPLOYMENT.md) -- the short
version: build `backend/chroma_db/` locally, commit it, set
`OPENAI_API_KEY` in the Vercel dashboard, then `vercel --prod`.

## Disclaimer

This assistant provides legal **information** for educational purposes
only, grounded in a small sample document set. It is **not** a
substitute for professional legal advice. Consult a licensed advocate
for guidance on any actual legal matter.
