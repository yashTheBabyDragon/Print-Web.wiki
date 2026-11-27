# Installation

Print-Web is deployed using Docker Compose (`postgres`, `backend`, and `frontend` containers). Pre-built GHCR images support `linux/amd64` and `linux/arm64` (including Debian, Ubuntu, and Raspberry Pi OS 64-bit).

## Option 1: Automated Debian / Ubuntu Installer

On Debian 11/12/13 or Ubuntu, run the installer script as root:

```bash
curl -fsSL https://raw.githubusercontent.com/yashTheBabyDragon/Print-Web/main/deploy/install-debian.sh | sudo bash
```

The script performs the following steps:

1. Installs `git`, `curl`, `ca-certificates`, `gnupg`, `jq`, and `openssl`.
2. Installs Docker Engine and the Docker Compose plugin from the official Docker apt repository if not already present.
3. Clones the repository into `/opt/print-web` and checks out the latest release tag.
4. Generates `/opt/print-web/.env` with random `JWT_SECRET` and `POSTGRES_PASSWORD` values (existing `.env` files are preserved).
5. Pulls pre-built GHCR images and starts the stack with `docker compose up -d --no-build --remove-orphans`.
6. Installs `print-web-update.service` and `print-web-update.path` for on-demand updates (no scheduled auto-updates).
7. Verifies `http://127.0.0.1:8000/api/health`.

### Installer Environment Overrides

You can override defaults before piping to `bash`:

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `PRINT_WEB_DIR` | `/opt/print-web` | Target installation directory |
| `PRINT_WEB_HTTP_PORT` | `80` | Host port for the frontend Nginx container |
| `PRINT_WEB_BACKEND_PORT` | `8000` | Localhost port bound for backend healthchecks |
| `PRINT_WEB_DOMAIN` | `_` | Domain name used to populate `CORS_ORIGINS` |
| `PRINT_WEB_REF` | `latest` | Git tag or branch to deploy |
| `PRINT_WEB_LOCAL_BUILD` | `false` | Set `true` to build images locally instead of pulling from GHCR |

## Option 2: Manual Docker Compose

Clone the repository and create `.env` from `.env.example`:

```bash
git clone https://github.com/yashTheBabyDragon/GGPrint-Web.git
cd GGPrint-Web
cp .env.example .env
```

Edit `.env` and set strong values for `POSTGRES_PASSWORD` and `JWT_SECRET` (at least 16 characters; generate with `openssl rand -hex 32`). Keep `DEV_SEED=false` in production.

Start the stack:

```bash
docker compose pull
docker compose up -d --no-build --remove-orphans
```

Or build locally:

```bash
docker compose up -d --build
```

## First-Run Setup

When `DEV_SEED=false` and no admin account exists in the database, Print-Web boots in setup mode (`needs_setup: true` from `/api/auth/mode`).

1. Open the portal in a browser to launch the first-run setup wizard, or generate a time-limited setup link from the backend container:
   ```bash
   docker compose exec backend print-web-cli trigger-setup --base-url http://your-host
   ```
2. Complete the wizard to create the Main Admin account, test OrcaSlicer, and configure FDM Monster.

To create or reset a Main Admin account directly from the CLI:

```bash
docker compose exec backend print-web-cli create-admin --username admin --name "Admin"
```

Pass `--reset` to update an existing admin password.
