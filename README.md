# AfriTrust

Monorepo umbrella for **AfriTrust**, a multi-tenant identity verification (KYC) platform. Application code lives in two Git submodules:

| Submodule | Role |
|-----------|------|
| [afri-trust-backend](afri-trust-backend) | FastAPI API, verification pipeline, Web SDK |
| [afri-trust-frontend](afri-trust-frontend) | React + Vite dashboard and identity UI |

![screenshot](./app_screenshot.png)

---

## Clone this repository (with submodules)

Submodules must be initialized so `afri-trust-backend` and `afri-trust-frontend` are populated.

```bash
git clone --recurse-submodules git@github.com:bushmusi/afri-trust.git
cd afri-trust
```

If you already cloned without submodules:

```bash
git submodule update --init --recursive
```

To pull upstream changes later (parent repo + submodule commits):

```bash
git pull
git submodule update --init --recursive
```

---

## Where to read more

- **Backend**: [afri-trust-backend/README.md](afri-trust-backend/README.md) — local Python setup, REST/Web SDK, Docker Compose (API + nginx).
- **Frontend**: [afri-trust-frontend/README.md](afri-trust-frontend/README.md) — `npm run dev`, and **Docker Compose full stack** (SPA + API from one command).

---

## Docker Compose (full stack)

From the frontend submodule, after configuring `afri-trust-backend/.env.production`:

```bash
cd afri-trust-frontend
docker compose up --build
```

See [afri-trust-frontend/README.md](afri-trust-frontend/README.md) for ports and environment variables.
