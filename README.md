# AfriTrust — Identity Frontend

React (Vite + TypeScript) dashboard and identity UI for **AfriTrust**, the multi-tenant KYC / identity verification platform. In production-style Docker setups, the static app is served by nginx and talks to the FastAPI backend on the **same origin** via `/v1` (no browser CORS for API calls).

For backend concepts, admin APIs, and the embeddable Web SDK, see **`afri-trust-backend`** and its [docs/ARCHITECTURE.md](../afri-trust-backend/docs/ARCHITECTURE.md).

---

## Prerequisites

- **Node.js** 20+ (project uses Node 22 in Docker)
- **npm** (lockfile: `package-lock.json`)

For Docker: **Docker Engine** and **Docker Compose** (v2 plugin).

---

## Local development (without Docker)

```bash
cd afri-trust-frontend
npm ci
npm run dev
```

Vite dev server runs (by default) at http://localhost:5173. Point the app at your API using your `.env` / Vite variables (see `VITE_*` in the codebase), typically a local backend at `http://localhost:8000` during development.

```bash
npm run build    # production build
npm run preview  # preview production build locally
```

---

## Docker Compose (full stack: frontend + API)

The recommended way to run **both** the SPA and the backend is from **this** directory. Compose builds the backend from `../afri-trust-backend` and the frontend from the current folder. The frontend container listens on a single public port and **proxies** `/v1/`, `/sdk/`, and `/verify` to the `api` service so the browser uses same-origin URLs.

### 1. Backend environment

Create **`afri-trust-backend/.env.production`** (Compose mounts it into the API container). You can start from the backend example:

```bash
cp ../afri-trust-backend/.env.example ../afri-trust-backend/.env.production
# Edit ../afri-trust-backend/.env.production — set JWT_SECRET_KEY, API_KEY_PEPPER, DATABASE_URL, etc.
```

### 2. Start the stack

From **`afri-trust-frontend`**:

```bash
docker compose up --build
```

Add `-d` to run detached.

### 3. URLs and ports

| Service   | Host port | Use |
|-----------|-----------|-----|
| `frontend` | **18088** (default) | Main app — http://localhost:18088 |
| `api`      | **18089** | Direct API (debugging) — e.g. http://localhost:18089/docs |

The default host port for the UI is **`PORT=18088`** mapped to nginx inside the frontend service. Override when starting:

```bash
# Linux / macOS (Git Bash)
PORT=3000 docker compose up --build
```

```powershell
# Windows PowerShell
$env:PORT = "3000"; docker compose up --build
```

Open **http://localhost:18088** (or your `PORT`) for the dashboard. API calls from the browser go to **`/v1/...`** on that same host.

### Optional Compose / build arguments

Set these in the shell or a `.env` file next to `docker-compose.yml` (Compose reads variable substitution automatically):

| Variable | Purpose |
|----------|---------|
| `PORT` | Host port for the frontend nginx container (default: `18088`). |
| `COMPOSE_VITE_API_BASE_URL` | Usually **leave unset** so the SPA uses same-origin `/v1`. Set only if the built app must call an API on another origin (e.g. `https://api.example.com`). |
| `VITE_USE_LIVE_API` | Passed as a build arg (default `true`). |
| `VITE_USE_MOCK_API` | Optional build arg for mock API behavior. |
| `VITE_ASSISTANT_MODEL_AUTODOWNLOAD` | Optional; assistant-related build-time flag. |

The frontend `Dockerfile` bakes `VITE_*` values at **build** time; change them and rebuild the `frontend` image if you need different client behavior.

### Volumes

Compose defines `uploads` and `db_data` volumes shared with the API container so uploads and the database survive restarts (when using local/SQLite-style paths configured in `.env.production`).

---

## Project scripts

| Script | Command |
|--------|---------|
| Dev server | `npm run dev` |
| Production build | `npm run build` |
| Lint | `npm run lint` |
| Preview build | `npm run preview` |

---

## Related repositories

- **[afri-trust-backend](../afri-trust-backend)** — FastAPI service, Swagger at `/docs`, Web SDK under `/sdk`, Docker Compose for **API-only** deployment.
