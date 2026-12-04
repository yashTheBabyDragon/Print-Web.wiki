# Development

Print-Web consists of a Python 3.13 FastAPI backend (`backend/`) and a React 18 / TypeScript / Vite frontend (`frontend/`).

## Backend Setup

Requirements: Python 3.13 or newer.

```bash
cd backend
python -m venv .venv
# Linux / macOS: source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -e ".[dev]"
```

Run the backend test suite:

```bash
pytest -v
```

Start the development API server with demo seed data (`DEV_SEED=true` uses SQLite at `backend/data/printweb.db` and mock slicer/printer adapters by default):

```bash
DEV_SEED=true uvicorn app.main:app --reload --port 8000
```

When `DEV_SEED=true`, `seed_database` creates demo accounts including the seeded Admin (`0000001` / `admin123`). Never use `DEV_SEED=true` in production.

## Frontend Setup

Requirements: Node.js 22 (as used in `.github/workflows/ci.yml`).

```bash
cd frontend
npm ci
```

Run the frontend test suite (Vitest) and type-check/build:

```bash
npm test
npm run build
```

Start the Vite dev server:

```bash
npm run dev
```

## Remote Slicer Node (`slicer-node/`)

The standalone remote OrcaSlicer worker lives in `slicer-node/`. Run it locally in mock mode (no OrcaSlicer binary required) and execute its pytest suite:

```bash
cd slicer-node
pip install -e ".[dev]"
pytest -v
SLICER_NODE_MODE=mock SLICER_NODE_ALLOW_UNAUTHENTICATED=true uvicorn app.main:app --reload --port 8090
```

Validate the interactive installer script syntax:

```bash
bash -n slicer-node/install.sh
```

## CI and Container Builds

`.github/workflows/ci.yml` runs on pushes and pull requests to `main`:

1. `backend`: installs `.[dev]` on Python 3.13 and runs `pytest -v`.
2. `frontend`: installs via `npm ci` on Node 22, runs `npm test`, and runs `npm run build` (`tsc --noEmit && vite build`).
3. `slicer-node`: installs `.[dev]` on Python 3.13, runs `pytest -v`, and validates `bash -n install.sh`.
4. `docker`: builds `backend/Dockerfile`, `frontend/Dockerfile`, and `slicer-node/Dockerfile` for `linux/amd64` and `linux/arm64`.

`.github/workflows/release-docker.yml` publishes multi-arch manifests for all three services (`print-web-backend`, `print-web-frontend`, and `print-web-slicer-node`) to GHCR when a GitHub Release is published.
