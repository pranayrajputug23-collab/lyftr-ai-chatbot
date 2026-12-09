# Lyftr AI Chatbot

## 1. Project Overview

Lyftr AI is a full-stack, multi-turn chat application. A React/Vite browser client sends each new user message to a FastAPI backend. The backend loads that session's prior messages from SQLite, asks a model through LiteLLM, returns the answer and per-request metadata, and saves successful exchanges.

The repository supports local development with Docker Compose or separate frontend/backend processes. The documented deployment is a Vercel frontend and an AWS EC2 backend exposed temporarily through a Cloudflare Quick Tunnel. The deployment URLs and their verification date are recorded in [Live URLs](#6-live-urls).

## 2. Features

- Responsive React chat UI with a new session ID on each page load.
- Sends the latest user message and session ID; the backend builds model context from stored history.
- Optional system prompt, Enter-to-send, loading state, readable errors, automatic scroll, and input clearing after send.
- Per-assistant-response source, model, latency, input-token, and output-token metadata.
- FastAPI validation trims messages before checking the 1–4,000 character limit; session IDs are trimmed and limited to 128 characters.
- SQLite message history separated by session ID. Successful user/assistant pairs are committed transactionally; failed inference is not saved.
- LiteLLM local response caching and ordered multi-key provider fallback for HTTP 429, quota/rate-limit errors, and provider 5xx responses.
- Optional request-level failure simulation through `X-Simulate-Failure`; disabled by default.
- Docker health checks, persistent named volume, Nginx reverse proxy for local Compose, and Makefile shortcuts.

## 3. Technology Stack

| Area | Technologies |
| --- | --- |
| Frontend | React 19, Vite 6, JavaScript, CSS |
| Backend | Python 3.12 image, FastAPI, Uvicorn, Pydantic 2 |
| Model gateway | LiteLLM 1.74.9; provider/model and keys are environment-configured (Groq is the deployment example) |
| Persistence | SQLite; database path defaults to `/data/app.db` in Docker |
| Containers | Multi-stage Dockerfiles, Docker Compose, Nginx unprivileged image |
| Frontend hosting plan | Vercel, with `frontend/` as project root |
| Backend hosting plan | AWS EC2 running the backend Compose service |
| Temporary HTTPS plan | Cloudflare Quick Tunnel (`trycloudflare.com`); temporary and not a stable production address |
| Tests | Pytest for backend; Vitest and Testing Library for frontend |

## 4. Architecture and Request Workflow

```mermaid
flowchart LR
    Browser[Browser: React and Vite UI]
    Vercel[Vercel static frontend]
    Tunnel[Temporary HTTPS URL: Cloudflare Quick Tunnel]
    CF[Cloudflare edge and tunnel]
    Proxy[Nginx: local Compose only]
    API[FastAPI on port 8000]
    LLM[LiteLLM gateway and local cache]
    Groq[Configured LLM provider, such as Groq]
    DB[(SQLite at /data/app.db)]

    Browser --> Vercel
    Browser -->|VITE_API_BASE_URL / POST /chat| Tunnel
    Tunnel --> CF --> API
    Browser -->|Local Compose: /api/*| Proxy --> API
    API -->|Read/write session history| DB
    API --> LLM --> Groq
    LLM -->|Cache hit| API
```

In local Docker Compose, the browser calls the same-origin `/api/...` path served by Nginx. Nginx forwards it to the `backend` service on the private Compose network and removes the `/api` prefix. In a Vercel deployment, the browser calls the public HTTPS URL configured in `VITE_API_BASE_URL`; it must never use the Docker-only hostname `backend`.

Request lifecycle:

1. The frontend creates a fresh session ID when the page loads.
2. It sends `POST /chat` with the session ID, latest message, and optional system prompt. It does not submit the whole conversation.
3. FastAPI trims and validates the message, then loads prior messages for that session from SQLite.
4. The backend assembles the system prompt, prior turns, and latest message. LiteLLM checks its response cache and calls the configured provider when needed.
5. If a key receives a retryable provider failure, LiteLLM integration tries the next configured key. A successful response includes usage, latency, source, key ID, and fallback count.
6. Only a successful response is stored. The user and assistant messages are written in one SQLite transaction; the assistant record includes metadata.
7. The browser renders the reply and compact metadata. The next message in that page session uses the newly saved history.

The session ID is used by the backend for SQLite lookup and is not part of the message list sent to LiteLLM. The system prompt and complete conversation context are part of the model request, so they affect cache matching.

## 5. Project Structure

```text
.
├── backend/
│   ├── app/
│   │   ├── routers/          # /health, /chat, and session history routes
│   │   ├── services/         # LiteLLM/cache setup and session service
│   │   ├── config.py         # Environment-backed settings
│   │   ├── database.py       # SQLite schema and transactions
│   │   ├── schemas.py        # Request/response validation
│   │   └── main.py           # FastAPI app and CORS setup
│   ├── tests/                # Pytest API and LLM service tests
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/
│   ├── src/                  # React UI, API client, styles, and Vitest tests
│   ├── .env.example          # Local Vite API URL placeholder
│   ├── Dockerfile
│   ├── nginx.conf            # Static hosting and local /api reverse proxy
│   ├── vercel.json           # Vite build/output and SPA rewrite configuration
│   ├── package.json
│   └── vite.config.js
├── docs/
│   ├── architecture.md
│   └── deployment.md
├── .dockerignore
├── .env.example              # Compose/backend placeholders; no real keys
├── .gitignore
├── docker-compose.yml
├── Makefile
└── README.md
```

Actual `.env` and `.env.local` files, databases, virtual environments, `node_modules`, and build output are local/generated files and are not included in this tree.

## 6. Live URLs

The following deployment URLs were checked on **December 9, 2026**:

- Frontend (Vercel): [https://lyftr-ai-chatbot-rho.vercel.app/](https://lyftr-ai-chatbot-rho.vercel.app/) — HTTP 200.
- Backend health (Cloudflare Quick Tunnel): [https://geek-addresses-kevin-conservative.trycloudflare.com/health](https://geek-addresses-kevin-conservative.trycloudflare.com/health) — HTTP 200 with a JSON response.

The frontend URL served the deployed page, and the backend health endpoint responded successfully at the time of the check. Quick Tunnel hostnames are temporary and may change when the tunnel restarts; update both this link and Vercel's `VITE_API_BASE_URL` if that happens.

## 7. API Documentation

The backend routes are mounted at the root path. The `/api` prefix is only used by the local frontend/Nginx proxy; it is stripped before forwarding to FastAPI. FastAPI’s interactive `/docs` and OpenAPI endpoints are disabled.

### `GET /health`

Checks SQLite reachability and whether at least one API key is configured. It does not call the provider or validate that the keys are accepted.

Successful response (`200`):

```json
{
  "status": "ok",
  "keys_configured": 2,
  "cache_enabled": true
}
```

Returns `503` with `{"detail":"service not ready"}` if SQLite is unreachable or no keys are configured.

### `POST /chat`

Request body:

```json
{
  "session_id": "example-session-001",
  "message": "Hello!",
  "system_prompt": "You are a concise assistant."
}
```

`system_prompt` is optional. `session_id` must be a non-empty string of at most 128 characters after trimming. `message` is trimmed and must contain 1–4,000 characters.

Successful response (`200`):

```json
{
  "session_id": "example-session-001",
  "reply": "Hello! How can I help?",
  "metadata": {
    "resolution_source": "LIVE_INFERENCE",
    "model": "provider/model-name",
    "latency_ms": 428,
    "input_tokens": 18,
    "output_tokens": 9,
    "key_id": "key_1",
    "fallback_attempts": 0
  }
}
```

Metadata fields:

- `resolution_source`: `LIVE_INFERENCE` for a provider call, or `LLM_CACHE` for a LiteLLM cache hit.
- `model`: model name returned by LiteLLM/provider.
- `latency_ms`: measured request time in integer milliseconds.
- `input_tokens`, `output_tokens`: provider usage counts (zero if usage is absent).
- `key_id`: ordered identifier such as `key_1`, never the API key value; `null` for cache hits.
- `fallback_attempts`: keys skipped before success; cache hits report zero.

A cache-hit response has the same usage metadata when LiteLLM supplies it, with `resolution_source: "LLM_CACHE"`, `key_id: null`, and `fallback_attempts: 0`. Validation errors return `422`. If every configured provider key is unavailable, the endpoint returns `503` with `{"detail":"all providers unavailable"}`. Failed inference is not added to history.

Optional failure simulation is disabled unless `ENABLE_FAILURE_SIMULATION=true`. When enabled, an API client can send `X-Simulate-Failure: key_1=429` to exercise fallback. Supported simulated statuses are 429, 500, 502, and 503; use `*=503` to simulate all keys failing. Do not enable this in a public deployment.

### `GET /sessions/{session_id}/messages`

Returns messages oldest-first for that session. A successful exchange contributes one user message and one assistant message; assistant messages include metadata.

```json
{
  "session_id": "example-session-001",
  "messages": [
    { "role": "user", "content": "Hello!" },
    {
      "role": "assistant",
      "content": "Hello! How can I help?",
      "metadata": {
        "resolution_source": "LIVE_INFERENCE",
        "model": "provider/model-name",
        "latency_ms": 428,
        "input_tokens": 18,
        "output_tokens": 9,
        "key_id": "key_1",
        "fallback_attempts": 0
      }
    }
  ]
}
```

An unknown or empty session returns `404` with `{"detail":"session not found"}`.

Example local request:

```bash
curl -X POST http://localhost:8000/chat \
  -H 'Content-Type: application/json' \
  -d '{"session_id":"example-session-001","message":"Hello!"}'
```

## 8. Run Locally with Docker

### Prerequisites

- Docker Desktop (Windows/macOS) or Docker Engine with the Docker Compose plugin.
- Two valid provider API keys are recommended for live responses and key fallback. The backend can start without keys, but `/health` returns 503 and live chat cannot succeed.
- GNU Make is optional. On Windows, use WSL/another Make environment or the direct Compose commands below.

### Install Docker Desktop on Windows

1. Check the current Windows and WSL requirements in [Docker's Docker Desktop installation guide](https://docs.docker.com/desktop/setup/install/windows-install/).
2. Download and run the installer, then restart Windows if prompted.
3. Start Docker Desktop and wait until its engine is running.
4. In PowerShell, verify `docker --version` and `docker compose version` both work.

Create the local environment file in the project root:

```powershell
Copy-Item .env.example .env
notepad .env
```

Set the provider/model and replace the key placeholders in the editor. Keep `.env` private; it is ignored by Git and excluded from Docker build contexts.

Start both services:

```sh
make up
```

Equivalent command when Make is unavailable:

```sh
docker compose up --build -d
```

Open <http://localhost:3000>. For service status and logs:

```sh
docker compose ps
make logs
# or: docker compose logs -f
```

Stop containers and the Compose network while preserving SQLite data:

```sh
make down
# or: docker compose down
```

The named volume `lyftr_ai_sqlite_data` is mounted at `/data` and stores `/data/app.db`. `make down`, `make clean`, and container rebuilds preserve the volume. Do not use `docker compose down -v` if you want to retain history. `make clean` removes local Compose containers/images but does not delete the named volume.

To inspect the stored message count without modifying the database:

```sh
docker compose exec -T backend python -c "import sqlite3; c=sqlite3.connect('file:/data/app.db?mode=ro', uri=True); print(c.execute('SELECT COUNT(*) FROM messages').fetchone()[0])"
```

Removing the named volume permanently deletes conversation history. Keep the volume and back up the database before any intentional reset.

To intentionally reset chat history, first make a backup, then run these commands from the project root:

```sh
docker compose down
docker volume rm lyftr_ai_sqlite_data
```

This permanently deletes all stored conversations. Do not run these commands if you want to keep the history; the next `make up` creates a new empty volume.

Other Makefile targets:

```sh
make rebuild   # rebuild images without the build cache
make clean     # remove containers and local Compose images; keep data volume
```

## 9. Run Locally without Docker

Use Python 3.12 (the backend Docker image version) and Node.js/npm. Run the backend and frontend in separate terminals. The backend reads environment variables from its process; it does not automatically load the root `.env` file.

### Backend — Windows PowerShell

```powershell
cd backend
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:LLM_API_KEYS = "<GROQ_KEY_1>,<GROQ_KEY_2>"
$env:LLM_PROVIDER = "groq"
$env:LLM_MODEL = "groq/openai/gpt-oss-120b"
$env:DATABASE_URL = "sqlite:///./app.db"
$env:ALLOWED_ORIGINS = "http://localhost:3000"
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

### Backend — macOS/Linux

```sh
cd backend
python3.12 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
export LLM_API_KEYS='<GROQ_KEY_1>,<GROQ_KEY_2>'
export LLM_PROVIDER='groq'
export LLM_MODEL='groq/openai/gpt-oss-120b'
export DATABASE_URL='sqlite:///./app.db'
export ALLOWED_ORIGINS='http://localhost:3000'
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

The local SQLite file is created as `backend/app.db` because these commands run from `backend/`. Keep key values in your shell’s private environment; do not commit them.

### Frontend

In a second terminal, copy the frontend environment example and install/run Vite:

```powershell
cd frontend
Copy-Item .env.example .env.local
npm ci
npm run dev
```

On macOS/Linux, replace `Copy-Item` with `cp .env.example .env.local`. The example sets `VITE_API_BASE_URL=http://localhost:8000`. Vite runs on port 3000. If you change the variable, restart Vite.

## 10. Environment Variables and Setup

Compose reads the root `.env.example` after you copy it to `.env`. For direct backend development, export/set backend variables in the shell as shown above. Vite reads `frontend/.env.local` for local development. `VITE_` variables are embedded in the browser build, so never put secrets in them.

| Variable | Used by | Default / example | Purpose |
| --- | --- | --- | --- |
| `LLM_API_KEYS` | Backend | Empty; comma-separated placeholders in `.env.example` | Ordered provider keys (`key_1`, `key_2`, etc.); keys remain backend-only |
| `LLM_PROVIDER` | Backend | `openai`; deployment example `groq` | LiteLLM provider prefix when the model string does not already include one |
| `LLM_MODEL` | Backend | `gpt-4o-mini`; deployment example `groq/openai/gpt-oss-120b` | Model passed to LiteLLM |
| `LLM_API_BASE` | Backend | Empty | Optional custom provider API base |
| `DATABASE_URL` | Backend | `sqlite:////data/app.db` in Compose | SQLite location; local example `sqlite:///./app.db` |
| `ALLOWED_ORIGINS` | Backend | `http://localhost:3000` | Comma-separated exact browser origins for CORS |
| `ENABLE_FAILURE_SIMULATION` | Backend | `false` | Enables the optional `X-Simulate-Failure` test header when true |
| `CACHE_ENABLED` | Backend | `true` | Enables/disables LiteLLM caching |
| `LITELLM_CACHE_TYPE` | Backend | `local` | LiteLLM cache type |
| `VITE_API_BASE_URL` | Frontend build | `http://localhost:8000` for Vite; `/api` for Compose | Public/browser-reachable API base; Vercel uses the current HTTPS backend URL |

For local Compose with a Groq provider, set `LLM_PROVIDER=groq` and `LLM_MODEL=groq/openai/gpt-oss-120b` in the root `.env`. For Vercel + EC2, set `VITE_API_BASE_URL` in Vercel to the current Quick Tunnel HTTPS URL, and set `ALLOWED_ORIGINS` on EC2 to the exact Vercel Production origin. Quick Tunnel URLs change when recreated.

## 11. Design Decisions

- **Backend-owned history:** The UI sends only the newest message. FastAPI queries SQLite by session ID and creates the full model context, keeping client behavior simple and sessions isolated.
- **Transactional persistence:** User and assistant rows are saved together only after successful inference. Assistant metadata is JSON in SQLite; failures do not create partial exchanges.
- **Provider fallback:** Keys are attempted in order. HTTP 429, quota/rate-limit errors, and provider 5xx responses are retryable. Responses/logged metadata use key identifiers, not key values.
- **LiteLLM cache:** LiteLLM’s built-in cache is configured locally by default. Matching uses the model and complete messages; session IDs are not sent to LiteLLM. A cache hit is reported as `LLM_CACHE`, keeps usage when available, has `key_id: null`, and reports zero fallback attempts.
- **CORS:** The backend uses the explicit `ALLOWED_ORIGINS` list. Use only the exact local/Vercel origins needed; do not use wildcard CORS for deployment.
- **Docker routing:** The browser calls Nginx at `/api/...` in local Compose; Nginx forwards to `backend:8000` on the internal network. In the current Compose file, host port 8000 is bound to loopback. In the Quick Tunnel deployment, `cloudflared` on EC2 connects to that loopback port.
- **SQLite scope:** SQLite and the named volume are simple for a single backend instance. The Docker volume maps to `/data`; on EC2 it resides on the EBS-backed Docker data filesystem. Back up/snapshot before terminating the instance.
- **Temporary HTTPS:** Quick Tunnel avoids a custom domain, but its generated URL is temporary and public to anyone who knows it. The chat API currently has no authentication or rate limiting, so use this only for a demo.

## 12. Verification and Testing

Run from the indicated directories:

```sh
# backend/ with the Python virtual environment active
python -m pytest -q

# frontend/
npm test
npm run build

# project root: parse Compose configuration without printing interpolated values
docker compose config --quiet
```

`/health` checks database reachability and that at least one key is configured; it does not test provider credentials. A real chat request is needed to verify provider access. The frontend Vitest suite uses a simulated API; it does not make real Groq calls. See the tests in `backend/tests/` and `frontend/src/App.test.jsx`.

For a manual fallback check, set `ENABLE_FAILURE_SIMULATION=true` only in a local `.env`, restart Compose, then send `X-Simulate-Failure: key_1=429` with a chat request. With two working keys, the response should report `key_id: "key_2"` and `fallback_attempts: 1`. A request using `X-Simulate-Failure: *=503` should return `503` and leave that session's history empty. Turn simulation back off after testing.

For a cache check, send the same first message with the same system prompt in two new session IDs. The second response should report `resolution_source: "LLM_CACHE"`, `key_id: null`, and zero fallback attempts; session IDs are not part of the LiteLLM message list.

Useful manual checks after Docker startup:

```sh
curl -i http://localhost:8000/health
curl -i http://localhost:3000/api/health
docker compose ps
```

## 13. Deployment

The deployment uses Vercel for the React/Vite frontend and AWS EC2 for the FastAPI backend in the existing Docker Compose setup. Vercel's project root is `frontend/`, with `npm ci`, `npm run build`, and `dist` as the install, build, and output settings. EC2 runs only the Compose `backend` service. The named Docker volume stores SQLite at `/data` on the instance's EBS-backed storage.

The backend is exposed over HTTPS through a Cloudflare Quick Tunnel; no custom domain or separate frontend container on EC2 is used. Set Vercel's `VITE_API_BASE_URL` to the current tunnel origin and EC2's `ALLOWED_ORIGINS` to the exact Vercel Production origin. The tunnel hostname is temporary and can change when the tunnel is restarted. The URLs and their December 9, 2026 verification result are in [Live URLs](#6-live-urls). See the [deployment guide](docs/deployment.md) for the setup procedure.

### Troubleshooting

- **Backend health returns `503`:** `/health` requires a reachable SQLite database and at least one configured provider API key. Check the backend container status and environment configuration without printing secret values.
- **The Vercel page loads but chat cannot connect:** Set `VITE_API_BASE_URL` to the current Quick Tunnel HTTPS origin (no `/api` suffix), then redeploy the frontend. Set `ALLOWED_ORIGINS` on EC2 to the exact Vercel Production origin, including `https://` and without a path or trailing slash; recreate the backend after changing its environment.
- **The Quick Tunnel URL stops working:** Quick Tunnel URLs are temporary. Restarting `cloudflared` can produce a different hostname; update Vercel's `VITE_API_BASE_URL` and redeploy when that happens. The tunnel process must remain running for the backend to be reachable.
- **Local Compose frontend cannot reach the API:** Use the browser-facing `http://localhost:3000/api/...` path so Nginx can proxy to the backend on the Compose network. The Docker-only hostname `backend` is not a browser URL.
- **`make` is not recognized:** Install GNU Make or use the direct `docker compose` commands listed above.
- **Docker daemon is unavailable:** Start Docker Desktop and wait for its engine to become ready, then retry.
- **A local port is already in use:** Stop the process using port 3000 or 8000, or adjust the host-side port mapping for local use.
- **Providers are unavailable:** Check the configured provider/model and key validity or quota. Keep real provider keys in the backend environment only.
- **History appears empty after a container restart:** Confirm the named volume `lyftr_ai_sqlite_data` still exists and `DATABASE_URL` points to `/data/app.db`.

## 14. Setup Used

The repository’s existing setup notes identify Visual Studio Code and Codex as development tools. Runtime dependencies and commands are documented above; editor choice does not affect the app. The backend Dockerfile uses Python 3.12, the frontend Dockerfile uses Node 22 to build and an unprivileged Nginx image to serve the static site.

## 15. Bonus Features

- `data-testid` hooks support frontend interaction tests and UI automation.
- Failure simulation can exercise the retry path without intentionally exhausting provider quota (disabled by default).
- Health checks are defined for both Compose services.
- The backend and frontend use multi-stage images; the backend runs as a non-root user and frontend uses unprivileged Nginx.
- Makefile shortcuts include `up`, `down`, `logs`, `rebuild`, and `clean`; `clean` preserves the database volume.

## 16. Future Improvements

- Add authentication, request rate limits, and abuse monitoring before broad public access.
- Replace the temporary Quick Tunnel with a stable HTTPS endpoint when a durable deployment URL is required.
- Add automated SQLite backups and restore testing; consider a server database if the backend needs multiple instances or higher write concurrency.
- Add automated deployment smoke tests and a process to update this README’s Live URLs only after checking the actual deployed endpoints.
