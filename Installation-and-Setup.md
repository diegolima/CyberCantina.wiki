# Installation & Setup

CyberCantina runs as a two-service web application: a Python FastAPI backend backed by SQLite, and a React + TypeScript frontend served via Vite (development) or Nginx (Docker).

---

## Option 1: Docker Compose (Recommended for Self-Hosting)

Pre-built container images (`diegolima/cybercantina-backend:alpha` and `diegolima/cybercantina-frontend:alpha`) are published via GitHub Actions on `main`.

### 1. Download Compose File

```bash
curl -O https://raw.githubusercontent.com/diegolima/CyberCantina/main/docker-compose.yml
```

Default settings work out of the box—first-time users do not need a `.env` file to get started (see [Environment Variables Reference](#environment-variables-reference) below if you want to customize ports or URLs later).

### 2. Start the Stack

```bash
docker compose up -d
```

Open **`http://localhost:3000`** in your browser.

To update to the latest alpha container images at any time:

```bash
docker compose pull && docker compose up -d
```

### Linux Docker + Host Ollama Networking

`docker-compose.yml` adds `host.docker.internal:host-gateway` automatically so the backend container can reach an Ollama server on your host machine. On Linux, ensure Ollama binds to all interfaces and keeps **at least two models loaded in memory**—CyberCantina pairs a creative **Actor** model with a lightweight **Clerk** model each turn, so keeping both loaded avoids slow model-swapping delays on every message (unless you share one model via **Clerk Mirrors Actor**):

```bash
OLLAMA_HOST=0.0.0.0:11434 OLLAMA_MAX_LOADED_MODELS=2 ollama serve
```

See [Crucial Tip for Local Ollama Setups](Providers-Models-and-Embeddings#crucial-tip-for-local-ollama-setups) and [Context Sizing & Performance](Context-Sizing-and-Performance) for pairing local models and tuning `num_ctx` (`12k` Actor / `8k` Clerk defaults).

> If you expose Ollama beyond localhost, place it behind a firewall or reverse proxy rather than exposing port `11434` to untrusted networks.

### Public Hosting with Browser Inference (Zero Server GPU)

You can host CyberCantina on a minimal-cost CPU-only VPS and let visitors use their own GPUs via **In-Browser WebGPU** or **Local Ollama (Browser)**:

* **Serve over `https://`:** Both WebGPU (`navigator.gpu`) and Chrome/Firefox Local Network Access permission prompts for `http://localhost:11434` require a secure HTTPS origin.
* **WebSocket upgrade support:** Ensure your reverse proxy (Nginx, Caddy, Cloudflare) forwards `Upgrade`/`Connection` headers on `/api/local-relay/ws` and sets `CYBERCANTINA_ALLOWED_ORIGINS` to your public HTTPS origin.
* **Single backend worker:** The browser relay hub (`LocalRelayHub`) holds WebSocket sessions in-memory alongside SQLite, so run `uvicorn` with a single worker (`--workers 1`).
* **Low-RAM embedding option:** Docker images pre-bundle `fastembed` (`BAAI/bge-small-en-v1.5`, ~67 MB ONNX) and enable it by default; on ultra-constrained hosts you can switch **Embedding Engine** to `local_hash` in **Admin Settings → Models** for zero neural embedding RAM.

---

## Option 2: Build from Source

### A. Docker Compose (Source Build)

```bash
git clone https://github.com/diegolima/CyberCantina.git
cd CyberCantina
docker compose -f docker-compose.dev.yml up --build
```

Open **`http://localhost:3000`**.

### B. Bare-Metal Local Development

#### Prerequisites
* **Python `>= 3.14`** (required by `backend/pyproject.toml`)
* **Node.js 22 LTS** (or compatible Node + `npm`)
* **`ffmpeg` & `ffprobe`** (included automatically in the Docker backend image; required in bare-metal environments for image-linked `MP4`/`WebM` video codec validation and automatic first-frame WebP poster extraction)

#### 1. Backend (FastAPI / SQLite)

```bash
cd backend
python3.14 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

Docker images pre-install the `embeddings` extra and pre-bake the `BAAI/bge-small-en-v1.5` ONNX weights into the image for instant offline startup. For bare-metal installs, include the optional `embeddings` extra to enable default `fastembed` semantic embeddings (otherwise bare-metal stays on zero-dependency `local_hash` fallback):

```bash
pip install -e ".[dev,embeddings]"
```

Run the backend API server:

```bash
uvicorn app.main:app --reload --port 8000
```

Interactive OpenAPI/Swagger documentation is available at `http://localhost:8000/docs` (or `http://localhost:3000/docs` behind Nginx in Docker).

#### 2. Frontend (React / Vite)

```bash
cd frontend
npm install
npm run dev
```

Open **`http://localhost:5173`**.

---

## Environment Variables Reference

If you want to customize Docker defaults (such as host port or a fixed secret key), you can optionally download `.env.example` into `.env` in the same folder as `docker-compose.yml`:

```bash
curl -O https://raw.githubusercontent.com/diegolima/CyberCantina/main/.env.example
cp .env.example .env
```

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `PORT` | `3000` | Host port mapped to the frontend Nginx container in Docker Compose. |
| `CYBERCANTINA_DB_PATH` | `backend/cybercantina.db` (`/data/cybercantina.db` in Docker) | SQLite database file path. |
| `CYBERCANTINA_SETTINGS_PATH` | `backend/cantina_settings.json` (`/data/cantina_settings.json` in Docker) | Global runtime settings JSON path. |
| `CYBERCANTINA_MEDIA_DIR` | `backend/data/media` (`/data/media` in Docker) | Directory storing unified image/video media assets (`assets/`), built-in showcase media, and transient `.staging/` uploads. |
| `CYBERCANTINA_SECRET_KEY` | Auto-generated `.cantina_secret.key` beside DB | Optional base64 Fernet key encrypting stored provider bearer tokens at rest. |
| `CYBERCANTINA_ALLOWED_ORIGINS` | Localhost ports `5173`, `3000`, `8000` | Comma-separated list of allowed CORS and WebSocket relay origins when hosting behind a custom domain. |
| `CYBERCANTINA_ALLOW_USER_PROVIDERS` | `false` | Set to `true` to enable BYOP (personal providers and model overrides) from startup. |
| `CYBERCANTINA_NO_DEFAULT_PROVIDER` | `false` | Set to `true` on zero-inference public hosts to skip seeding a global Ollama provider (paired with `CYBERCANTINA_ALLOW_USER_PROVIDERS=true`, new accounts auto-provision Browser WebGPU). |
| `CYBERCANTINA_COOKIE_SECURE` | `auto` | Controls the `Secure` session cookie attribute (`auto` enables `Secure` on direct HTTPS or trusted proxy HTTPS forwarding headers; `true`/`false` force the setting). |
| `CYBERCANTINA_ENABLE_API_DOCS` | `false` | Set to `true` to enable `/docs`, `/redoc`, and `/openapi.json` Swagger/OpenAPI endpoints (disabled by default for public deployments). |
| `CYBERCANTINA_ENABLE_HSTS` | `false` | Set to `true` when CyberCantina itself terminates or strictly fronts HTTPS to emit `Strict-Transport-Security` on trusted HTTPS requests. |
| `CYBERCANTINA_TRUST_CF_HEADERS` | `false` | Set to `true` when hosted behind Cloudflare and connecting peers are trusted proxies so `CF-Connecting-IP` is used for client IP attribution. |
| `CYBERCANTINA_TRUSTED_PROXY_HOPS` | `1` | Number of trusted rightmost reverse-proxy hops stripped from `X-Forwarded-For` when resolving client IP addresses. |
| `CYBERCANTINA_TRUSTED_PROXIES` | _(empty)_ | Optional comma-separated extra CIDRs treated as trusted reverse proxies beyond loopback and RFC1918/Docker private ranges. |
| `CYBERCANTINA_RATE_LIMIT_ENABLED` | `true` | Enables in-memory sliding-window rate limiting across auth, profile sensitive actions, and `.zcc` import inspection (`false` disables). |
| `CYBERCANTINA_PUBLIC_URL` | `https://cybercantina.io` | Public `HTTP-Referer` sent to external cloud LLM APIs such as OpenRouter when no `localhost` origin should be disclosed. |
| `CYBERCANTINA_MAX_IMPORT_UPLOAD_MB` | `100` | Maximum `.zcc`/import upload size accepted by `/api/import/inspect` (clamped between `1` and `1024` MB; non-ZIP character cards stay capped at `20` MB). |
| `ACTOR_BASE_URL` | `http://localhost:11434/v1` (`http://host.docker.internal:11434/v1` in Docker) | Initial default URL for seeding the Actor provider before providers are configured in the UI. |
| `ACTOR_API_KEY` | `ollama` | Initial default bearer key for legacy/seed Actor configuration. |
| `ACTOR_MODEL` | `llama3.1:8b` | Initial default Actor model name before auto-discovery or UI selection. |
| `CLERK_BASE_URL` | `http://localhost:11434/v1` (`http://host.docker.internal:11434/v1` in Docker) | Initial default URL for seeding the Clerk provider. |
| `CLERK_API_KEY` | `ollama` | Initial default bearer key for legacy/seed Clerk configuration. |
| `CLERK_MODEL` | `llama3.1:8b` | Initial default Clerk model name before auto-discovery or UI selection. |

---

## Persistent Data & Backups

In Docker, persistent state lives in the named volume `cybercantina_data` mounted at `/data`:

* `cybercantina.db` — Worlds, characters, personas, campaigns, turn trees, vector memory entries, users, passkeys, and providers.
* `cantina_settings.json` — Active model role selections, sampling defaults, memory tier limits, and policy toggles.
* `media/` — Uploaded and imported portraits, album images, world visuals, image-linked videos, and built-in starter media.
* `.cantina_secret.key` — Auto-generated `0600` Fernet symmetric key used to decrypt saved provider API keys/tokens (when `CYBERCANTINA_SECRET_KEY` is not set via environment).

> **Important:** Always back up `.cantina_secret.key` (or preserve your `CYBERCANTINA_SECRET_KEY` env var) alongside `cybercantina.db`. Without the key, saved provider API keys cannot be decrypted.

---

## Installing as a Desktop or Mobile App (PWA)

CyberCantina ships as a lightweight **installable app-shell Progressive Web App (PWA)**:

* **Desktop (Chrome, Edge, Chromium):** Open CyberCantina and click the **Install App** button in the Home Deck header (or the browser address bar's install icon) to launch it in a dedicated standalone window without browser tabs or URL chrome.
* **Mobile & Tablet (Android Chrome / iOS & iPadOS Safari):** On Android Chrome, tap **Install App** (or browser menu → **Install app**). On iOS/iPadOS Safari, tap **Share → Add to Home Screen** for a full-screen standalone experience with safe-area padding.
* **HTTPS Requirement for Self-Hosting:** Browsers only enable Service Workers and app installation on **secure origins** (`https://` behind a reverse proxy or Tailscale HTTPS, or `http://localhost` locally). Accessing a self-hosted instance over a plain `http://<lan-ip>` address gracefully runs CyberCantina as a standard web app without Service Worker install prompts.
* **Server Connection Required:** CyberCantina caches only the static UI shell (`index.html`, icons, JS/CSS bundles, and a branded retry page), never campaign or API data. Campaigns, CARE affective state, RAG memory, character media, and inference all require an active connection to your CyberCantina server; if the server is unreachable, a dark retry screen appears.

---

**Next:** [Providers, Models & Embeddings](Providers-Models-and-Embeddings)
