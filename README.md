# Customer Support RAG Assistant

A small, local-first portfolio project showing a support chat powered by
retrieval-augmented generation (RAG). FastAPI searches local support articles
with local embeddings, then asks Groq to draft an answer from the best
passages. The API returns the answer, source filenames, and retrieved text.

## What is included

- `GET /health` for a simple health check.
- `POST /documents` to add a UTF-8 `.txt` or `.md` article (up to 1 MB).
- `POST /chat` to retrieve passages and generate a grounded answer.
- `knowledge_base/` with five focused sample support articles.
- A browser chat and document-upload page at `/`.
- A local JSON vector index at `data/vector_store.json`; it is generated when
  the app is used and is not committed.
- `LEARNING_GUIDE.md` explaining the actual code and design choices.

The first request that needs embeddings downloads the FastEmbed model. Internet
access is also needed to call Groq for an answer.

## Requirements

- Python 3.10 or newer
- A Groq API key for answer generation

## Install and configure (Windows PowerShell)

From the project directory:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

The workspace may already have a `.env`. Keep it and make sure it contains your
own `GROQ_API_KEY` and a supported `MODEL_NAME`; do not overwrite it with the
example file. If `.env` does not exist, create it from the template:

```powershell
Copy-Item .env.example .env
notepad .env
```

Set `GROQ_API_KEY` to your own Groq API key. `MODEL_NAME` defaults to
`llama-3.3-70b-versatile`. Do not put the key in `static/index.html` or commit
`.env`. The key stays in the backend process. You can leave the default
`ALLOWED_ORIGINS` for local development.

## Run locally

Start FastAPI in PowerShell:

```powershell
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000) for the chat page.
FastAPI's interactive API documentation is at
[http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs). The health endpoint
is [http://127.0.0.1:8000/health](http://127.0.0.1:8000/health).

## Try it

1. Ask: **How long does a password reset link last?** The answer should use
   `account_access.md` and show its retrieved passage.
2. Ask: **Can I get a refund if I was charged twice?** The cancellation article
   says support must review the billing record; it does not promise a refund.
3. Ask about a topic not covered by the articles, such as **Do you offer
   weekend phone support?** If no passage clears the retrieval threshold, the
   assistant returns its “not enough information” response without calling
   Groq.
4. In **Add a support article**, upload a new `.txt` or `.md` file, then ask a
   question about it. The next chat request embeds the new file before
   retrieval.

Uploads are stored in `knowledge_base/`. Duplicate filenames are rejected, so
choose a new filename for each new article. To edit an existing article,
change that local file; its content fingerprint will cause the vector index to
refresh before the next search.

## Run the offline unit tests

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

These focused tests cover chunk boundaries/overlap, vector similarity,
filtering weak retrieval matches, the no-context fallback, and HTTP input
validation. They do not call Groq or download the embedding model.

## CORS when using a separate frontend

The included page is served by FastAPI and is same-origin. For a separate local
frontend, configure its exact development origin in `ALLOWED_ORIGINS` in `.env`
(comma-separated). Before deploying a real website, change that list to only
the exact HTTPS website origin, such as `https://support.example.com`, and
remove local origins. CORS controls which browser origins can read responses;
it is not authentication or protection against direct API clients.

###                          SCREENSHOTS 


<img width="1366" height="768" alt="Screenshot (288)" src="https://github.com/user-attachments/assets/b2b9ad3c-3a69-4ba3-b629-3f5c2f8f981e" />

<img width="1366" height="768" alt="Screenshot (289)" src="https://github.com/user-attachments/assets/9a3bfc58-12b3-4ef7-a54e-d0ef07f206cf" />

<img width="1366" height="768" alt="Screenshot (290)" src="https://github.com/user-attachments/assets/11228c95-e5c1-4c4b-a8c0-b57a91690463" />

<img width="1366" height="768" alt="Screenshot (291)" src="https://github.com/user-attachments/assets/40cd5718-0e68-48b0-8992-775598a61d63" />

<img width="1366" height="768" alt="Screenshot (292)" src="https://github.com/user-attachments/assets/4eb9fc64-ad85-4b7c-8778-9c9a3533ec66" />

<img width="1366" height="768" alt="Screenshot (293)" src="https://github.com/user-attachments/assets/f129fd73-6772-4ebe-a933-26eecb244117" />

<img width="1366" height="768" alt="Screenshot (294)" src="https://github.com/user-attachments/assets/4682bca2-99fc-4e02-b328-023e6926b438" />
