# Updating

Print-Web uses an on-demand updater (`deploy/update-from-release.sh`). Updates never run on an unattended schedule and never build containers on the host; they pull pre-built GHCR images for the target GitHub release tag.

## Updating from the Admin Web UI

When deployed with `deploy/install-debian.sh`, `print-web-update.path` watches `/opt/print-web/updater/request.json` and launches `print-web-update.service`.

1. Sign in as the **Main Admin** and open **Admin > Settings**.
2. In the **Updates** section, check the current version against the latest GitHub release (click refresh to re-query GitHub).
3. Click **Update** to queue the host update.
4. The backend writes `request.json` into `/updater`, and the host systemd `.path` unit runs `update-from-release.sh --from-trigger`.
5. Watch the status banner in **Admin > Settings** as it transitions from `updating` to `succeeded` (or `failed` if it rolled back).

## Updating from the CLI

Check if a newer release is available without changing anything:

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

## Backups and Automatic Rollback

Before pulling new images, `update-from-release.sh`:

1. Validates the release tag against `^[A-Za-z0-9._-]+$` (and runs `git verify-tag` if `PRINT_WEB_VERIFY_SIGNATURES=true`).
2. Dumps the running PostgreSQL container with `docker compose exec -T postgres pg_dump` into `/opt/print-web/backups/printweb-<version>-<timestamp>.sql.gz`, keeping the last 10 backups.
3. Checks out the release tag, updates `.print-web-version` and `.env`, pulls `backend` and `frontend` from GHCR, and restarts with `docker compose up -d --no-build --remove-orphans`.
4. Polls `http://127.0.0.1:8000/api/health` for up to 60 seconds. If the pull or health check fails, it automatically rolls back the git ref, `.env`, and containers to the previous version.
