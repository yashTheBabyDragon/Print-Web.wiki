# Configuration

Print-Web reads environment configuration from `.env` next to `docker-compose.yml` (`backend/app/config.py`) and runtime lab settings from **Admin > Settings**.

## Environment Variables (.env)

### Required Production Variables

| Variable | Default | Description |
| :--- | :--- | :--- |
| `POSTGRES_PASSWORD` | Required in Compose | Password for the PostgreSQL `printweb` user |
| `JWT_SECRET` | Required in prod | HS256 signing secret (minimum 16 characters; backend refuses to start if `DEV_SEED=false` and secret is weak or default) |

### Database and Ports

| Variable | Default | Description |
| :--- | :--- | :--- |
| `POSTGRES_DB` | `printweb` | PostgreSQL database name |
| `POSTGRES_USER` | `printweb` | PostgreSQL username |
| `FRONTEND_PORT` | `80` | Host port mapped to frontend Nginx port `80` |
| `BACKEND_PORT` | `8000` | Host port mapped on `127.0.0.1` to backend port `8000` |
| `DATABASE_URL` | `sqlite:///./data/printweb.db` | Overridden by `docker-compose.yml` to `postgresql+psycopg2://...` |

### Application and Auth

| Variable | Default | Description |
| :--- | :--- | :--- |
| `DEV_SEED` | `false` | Seeds demo accounts and enables mock slicer/printer modes when `true`. Keep `false` in production. |
| `INSTITUTION` | `3D Print Lab` | Institution name shown on the sign-in screen |
| `JWT_EXPIRE_MINUTES` | `10080` | JWT session lifetime in minutes (7 days by default) |
| `CORS_ORIGINS` | `["http://localhost:5173",...]` | JSON array of allowed origins. Include your HTTPS/HTTP domain in `.env`. |

### Slicer and Background Polling

| Variable | Default | Description |
| :--- | :--- | :--- |
| `ORCA_CLI_PATH_OVERRIDE` | `/usr/local/bin/orca-slicer-headless` | Path to the OrcaSlicer CLI wrapper inside the backend container |
| `POLL_INTERVAL_SECONDS` | `15` | Interval in seconds for polling FDM Monster and FilamentAPI |
| `DATA_DIR` | `/data` | Persistent storage for uploaded models, G-code jobs, and profiles |
| `SAMPLE_MODELS_DIR` | `/app/sample-models` | Directory containing built-in sample STL files |

### Updater and GHCR Images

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

## Runtime Settings in Admin > Settings

After installation, the Main Admin can adjust runtime settings directly in **Admin > Settings** without editing `.env`:

1. Update the **OrcaSlicer CLI path** and click **Test** to verify the binary.
2. Configure the **FDM Monster URL** and **API Key** for live printer queue syncing.
3. Enable or disable **FilamentAPI** and set its base URL to auto-sync loaded slot filaments.
4. Set **Max Concurrent Slices** (1 to 4) and default student **Max Active Grams** and **Max Print Minutes**.
5. Under **Remote Slicers**, choose the **Remote Slicing Mode** (`local`, `remote_preferred`, or `remote_only`), manage remote `slicer-node` workers, and generate enrollment tokens. See [Remote Slicing](https://github.com/yashTheBabyDragon/Print-Web/wiki/Remote-Slicing) for full setup instructions.
