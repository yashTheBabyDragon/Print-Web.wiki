# Installation

Print-Web runs as a Docker Compose stack (`postgres`, `backend`, and `frontend` containers). Pre-built images on GHCR support `linux/amd64` and `linux/arm64` (Debian, Ubuntu, and Raspberry Pi OS 64-bit).

## Option 1: Automated Debian / Ubuntu Installer

Run the installer script as root on Debian 11/12/13 or Ubuntu:

```bash
curl -fsSL https://raw.githubusercontent.com/yashTheBabyDragon/Print-Web/main/deploy/install-debian.sh | sudo bash
```

The script:

1. Installs `git`, `curl`, `ca-certificates`, `gnupg`, `jq`, and `openssl`.
2. Installs Docker Engine and the Docker Compose plugin from the official Docker apt repository if missing.
3. Clones the repository into `/opt/print-web` and checks out the latest release tag.
4. Generates `/opt/print-web/.env` with random `JWT_SECRET` and `POSTGRES_PASSWORD` values (existing `.env` files are preserved).
5. Pulls pre-built GHCR images and starts the stack with `docker compose up -d --no-build --remove-orphans`.
6. Installs `print-web-update.service` and `print-web-update.path` for on-demand updates (no scheduled auto-updates).
7. Verifies `http://127.0.0.1:8000/api/health`.

### Installer Environment Overrides

Set any of these variables before running the installer to customize the deployment:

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

Edit `.env` and set strong values for `POSTGRES_PASSWORD` and `JWT_SECRET` (minimum 16 characters; generate with `openssl rand -hex 32`). Keep `DEV_SEED=false` in production.

Start the stack from GHCR:

```bash
docker compose pull
docker compose up -d --no-build --remove-orphans
```

Or build images locally:

```bash
docker compose up -d --build
```

## First-Run Setup Wizard

When `DEV_SEED=false` and no admin account exists yet, opening Print-Web in your browser launches the 3-step **Setup Wizard**:

1. **System checks**: Verify the **OrcaSlicer CLI path** (`/usr/local/bin/orca-slicer-headless` inside Docker) and test your **FDM Monster URL** and **API Key**.
2. **Main Admin account**: Choose the admin username, display name, and password.
3. **Lab configuration**: Set your **Institution** name, **Max Concurrent Slices** (1 to 4), and default student **Max Active Grams** (default `100`) and **Max Print Minutes** (default `360`).

If you need to re-run setup or recover admin access later, use `print-web-cli` inside the backend container:

```bash
docker compose exec backend print-web-cli trigger-setup --base-url http://your-host
docker compose exec backend print-web-cli create-admin --username admin --name "Admin" --reset
```
