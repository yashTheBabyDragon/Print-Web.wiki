# Printers and OrcaSlicer

Print-Web separates slicing (handled by OrcaSlicer CLI in the `backend` container) from printer queue execution (handled by FDM Monster over HTTP).

## OrcaSlicer Integration

The backend Dockerfile bundles an extracted Linux OrcaSlicer AppImage at `/opt/orcaslicer-builtin` and wraps it with `xvfb-run` at `/usr/local/bin/orca-slicer-headless`.

* To omit the built-in AppImage when building locally, pass `--build-arg INSTALL_ORCASLICER=false`.
* To override the built-in binary with a host installation, mount it to `/opt/orcaslicer:ro` in `docker-compose.yml`.

### Vendor Catalog and Profiles

Staff with `printers:create_delete` or `profiles:manage` permissions can inspect OrcaSlicer's built-in vendor resources directly from the Admin dashboard (`/api/admin/orca-catalog/vendors`):

* Import printer definitions and their cover images from OrcaSlicer's resource directory (`/api/admin/orca-catalog/import-printer`).
* Import vendor filament profiles (`/api/admin/orca-catalog/import-filaments` and `/api/admin/filaments/import-orca`).
* Upload custom `.json` or `.ini` slicer profiles (`/api/admin/profiles`), preview and convert PrusaSlicer profiles (`/api/admin/profiles/preview-prusaslicer` and `/api/admin/profiles/import-prusaslicer`), and run test slices (`/api/admin/profiles/test-slice`).

To verify OrcaSlicer from the command line:

```bash
docker compose exec backend print-web-cli check-health
```

## FDM Monster and FilamentAPI

Print-Web polls FDM Monster and FilamentAPI every `POLL_INTERVAL_SECONDS` (15 seconds by default) to update printer status, queue counts, and loaded slot filaments.

* Configure the FDM Monster URL and API key during the first-run setup wizard or under **Admin > Settings** (`PATCH /api/admin/settings`).
* Sync printers from FDM Monster via `POST /api/admin/printers/sync`, or create and configure printers and multi-material slots (`PUT /api/admin/printers/{printer_id}/slots/{slot_index}`).
* Test FilamentAPI connectivity via `POST /api/admin/filament-api/test` and sync slot filaments via `POST /api/admin/printers/sync-filaments`.
