# Configuration

Print-Web reads configuration from environment variables (or a `.env` file next to `docker-compose.yml`) via `backend/app/config.py`.

## Required Production Variables

| Variable | Default | Description |
| :--- | :--- | :--- |
| `POSTGRES_PASSWORD` | Required in Compose | Password for the PostgreSQL `printweb` user |
| `JWT_SECRET` | Required in prod | HS256 signing secret (minimum 16 characters; backend refuses to start if `DEV_SEED=false` and secret is weak or default) |

## Database and Ports

| Variable | Default | Description |
| :--- | :--- | :--- |
| `POSTGRES_DB` | `printweb` | PostgreSQL database name |
| `POSTGRES_USER` | `printweb` | PostgreSQL username |
| `FRONTEND_PORT` | `80` | Host port mapped to frontend Nginx port `80` |
| `BACKEND_PORT` | `8000` | Host port mapped on `127.0.0.1` to backend port `8000` |
| `DATABASE_URL` | `sqlite:///./data/printweb.db` | Overridden by `docker-compose.yml` to `postgresql+psycopg2://...` |

## Application and Auth

| Variable | Default | Description |
| :--- | :--- | :--- |
| `DEV_SEED` | `false` | Seeds demo accounts and enables mock slicer/printer modes when `true`. Keep `false` in production. |
| `INSTITUTION` | `3D Print Lab` | Institution name shown on the login page |
| `JWT_EXPIRE_MINUTES` | `10080` | JWT session lifetime in minutes (7 days by default) |
| `CORS_ORIGINS` | `["http://localhost:5173",...]` | JSON array of allowed origins. Set to your HTTPS/HTTP domain in `.env`. |

## Slicer and Background Polling

| Variable | Default | Description |
| :--- | :--- | :--- |
| `ORCA_CLI_PATH_OVERRIDE` | `/usr/local/bin/orca-slicer-headless` | Path to the OrcaSlicer CLI wrapper inside the backend container |
| `POLL_INTERVAL_SECONDS` | `15` | Interval in seconds for polling FDM Monster and FilamentAPI |
| `DATA_DIR` | `/data` | Persistent storage for uploaded models, G-code jobs, and profiles |
| `SAMPLE_MODELS_DIR` | `/app/sample-models` | Directory containing built-in sample STL/3MF files |

## Updater and GHCR Images

| Variable | Default | Description |
| :--- | :--- | :--- |
| `PRINT_WEB_BACKEND_IMAGE` | `ghcr.io/yashthebabydragon/print-web-backend` | Backend container image |
| `PRINT_WEB_FRONTEND_IMAGE` | `ghcr.io/yashthebabydragon/print-web-frontend` | Frontend container image |
| `PRINT_WEB_IMAGE_TAG` | `latest` | Image tag pulled by `docker compose pull` |
| `PRINT_WEB_UPDATER_DIR` | `./data/updater` | Host directory mounted to `/updater` for on-demand update triggers |
| `GITHUB_REPO` | `yashTheBabyDragon/Print-Web` | GitHub repository queried for release tags |
| `GITHUB_TOKEN` | Empty | Optional token for private GHCR packages or higher GitHub API rate limits |
| `PRINT_WEB_VERIFY_SIGNATURES` | `false` | Set `true` in `.env` to require `git verify-tag` during updates |

## Docker Volumes

`docker-compose.yml` defines three named volumes:

* `printweb_pgdata` mounted at `/var/lib/postgresql/data`
* `printweb_data` mounted at `/data`
* `printweb_profiles` mounted at `/profiles`
