# Updating

Print-Web uses an on-demand updater (`deploy/update-from-release.sh`). Updates never run on an unattended schedule and never build containers on the host; they pull pre-built GHCR images for the target GitHub release tag.

## How the Updater Works

1. Validates the target release tag against `^[A-Za-z0-9._-]+$` (and optionally runs `git verify-tag` if `PRINT_WEB_VERIFY_SIGNATURES=true`).
2. Backs up the running PostgreSQL container with `docker compose exec -T postgres pg_dump` to compressed `.sql.gz` files in `/opt/print-web/backups/`, keeping the last 10 backups.
3. Checks out the release tag in git, updates `.print-web-version` and `.env` (`APP_VERSION` and `PRINT_WEB_IMAGE_TAG`).
4. Pulls `backend` and `frontend` images from GHCR and restarts the stack with `docker compose up -d --no-build --remove-orphans`.
5. Polls `http://127.0.0.1:8000/api/health` for up to 60 seconds. If the pull or health check fails, it rolls back the git ref, `.env`, and containers to the previous version.

## Updating from the CLI

Check if a newer release is available without modifying anything:

```bash
sudo /opt/print-web/deploy/update-from-release.sh --check
```

Update to the latest GitHub release:

```bash
sudo /opt/print-web/deploy/update-from-release.sh
```

Update to a specific release tag or force a re-pull:

```bash
sudo /opt/print-web/deploy/update-from-release.sh v1.2.0
sudo /opt/print-web/deploy/update-from-release.sh --force
```

## Updating from the Admin UI

When installed via `deploy/install-debian.sh`, `print-web-update.path` watches `/opt/print-web/updater/request.json` and launches `print-web-update.service`.

The Main Admin can check for updates (`GET /api/admin/system/update-status`) and trigger an update (`POST /api/admin/system/update-trigger`) from the Admin dashboard. The backend writes `request.json` into `/updater`, and the host systemd `.path` unit executes `update-from-release.sh --from-trigger`.
