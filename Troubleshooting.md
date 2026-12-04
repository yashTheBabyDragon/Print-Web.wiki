# Troubleshooting

This page maps common Print-Web error codes and symptoms to their causes and fixes.

## Slicing and 3D Workspace Errors

### `OUT_OF_BOUNDS` ("The model extends outside the build plate")

Part of the `.stl` mesh sits outside the selected printer's X, Y, or Z build volume. Click **Center** in the workspace toolbar, rotate the part, or use **Scale** to shrink it inside the bed boundaries.

### `SLICER_ERROR` or `SLICE_FAILED`

OrcaSlicer exited with an error while slicing the model with the selected machine, process, or filament profile.

1. Check that the printer has both a valid **Machine profile** and **Default process profile** assigned in **Admin > Printers & Profiles**.
2. Check that the selected filament has a valid **Orca filament profile** in **Admin > Filaments**.
3. Run a **Test slice** from **Admin > Printers & Profiles > OrcaSlicer Profiles** to inspect the raw OrcaSlicer output.
4. Verify the OrcaSlicer binary inside the backend container:
   ```bash
   docker compose exec backend print-web-cli check-health
   ```

### `SLICE_TIMEOUT` or `SLICE_QUEUE_FULL`

The slicing queue is saturated or a large model exceeded the slice timeout. Wait for active slices to finish, or increase `Max Concurrent Slices` (1 to 4) under **Admin > Settings** (Main Admin only).

### `JOB_NOT_SLICED`

The model was moved, rotated, scaled, or had supports toggled after slicing, or was never sliced. Click **Slice model** (or **Re-slice**) before clicking **Send to printer** or **Request approval**.

## Remote Slicer Node Errors

### `401 UNAUTHORIZED` / "Authentication failed: invalid API token"

The Bearer token configured in Print-Web does not match the `SLICER_NODE_API_TOKEN` running on the `slicer-node` container.

1. Open **Admin > Settings > Remote Slicers** and click **Rotate token** (or update the node token), then update `SLICER_NODE_API_TOKEN` on the remote container and restart it.
2. If using auto-enrollment (`pwse_...`), verify the node's `/var/lib/slicer-node` volume is writable so `SLICER_NODE_TOKEN_FILE` persists across restarts.

### `503 NODE_BUSY` or All Remote Nodes Offline

All remote nodes are at `max_concurrency` or unreachable from the Print-Web `backend` container.

1. Click **Test** on the node under **Admin > Settings > Remote Slicers** to inspect `/api/v1/status` and latency.
2. Check that the node's **Advertise URL** (`http://<host>:8090`) is reachable from the `backend` container (not `127.0.0.1` when running on a separate host).
3. In `remote_only` mode, Print-Web will not fall back locally; switch temporarily to `remote_preferred` if local fallback is desired.

### `504 SLICE_TIMEOUT` or Container OOM Kills

Large meshes need sufficient RAM and `/tmp` tmpfs space. Re-run [`slicer-node/install.sh`](https://github.com/yashTheBabyDragon/Print-Web/blob/main/slicer-node/install.sh) to allocate at least `1024m`–`2048m` RAM per container, or inspect `docker compose logs` on the worker host for OOM or OrcaSlicer errors.

## Printer and FDM Monster Errors

### `PRINTER_NOT_LINKED_FDM`

The selected printer is a standalone printer (`manual-...` ID) with no FDM Monster printer linked. Either click **Download G-code** to print manually, or link the printer to an FDM Monster printer under **Admin > Printers & Profiles** using **FDM Monster link**.

### `PRINTER_BUSY`

The selected printer's live status is `printing`. Wait for the current print to finish or select an `Idle` printer.

### `FDM_MONSTER_ERROR`

The backend could not reach FDM Monster, the API key was rejected, or FDM Monster rejected the queued file.

1. Open **Admin > Settings** and verify the **FDM Monster URL** (for example `http://fdm-monster:4000`) and **API Key**.
2. Click **Test** next to FDM Monster in **Admin > Settings** or run `docker compose exec backend print-web-cli check-health`.
3. Click **Sync FDM Monster** in **Admin > Printers & Profiles** to confirm printer IDs match.

## Account and Budget Errors

### `LIMIT_EXCEEDED`

The sliced job's weight plus your current active jobs (`Pending`, `Queued`, `Printing`) exceeds your `Max (g)` budget, or its duration exceeds your `Max (min)` limit. Use **Request approval** to send the job to your teacher for review, cancel an unused `Pending` or `Queued` job in **My Prints** to free grams, or ask your teacher to raise your quota.

### `ACCOUNT_PENDING_APPROVAL` or `ACCOUNT_REJECTED`

Your DA number was not in a class roster when you registered, so your account requires teacher approval. Ask the teacher you selected during registration to approve your account in **Approvals**.

### `INVALID_TEACHER_SELECTION` or `TEACHER_REQUIRED`

You are enrolled in multiple classes and did not select a teacher for an approval request, or selected a teacher who does not own any of your enrolled classes. Pick one of the teachers whose class you are enrolled in from the **Assign to teacher** dropdown.

## Setup and Updater Diagnostics

### `SETUP_LOCKED`

An admin account already exists and no valid setup token was provided, or the setup token expired. Sign in as the existing admin, or generate a new time-limited setup URL from the server:

```bash
docker compose exec backend print-web-cli trigger-setup --base-url http://your-host
```

### Web UI Update Does Not Start

The host `print-web-update.path` systemd unit is not active, or `/updater` permissions do not allow the backend container to write `request.json`. On the host, check the systemd path unit and logs, or run the updater manually:

```bash
sudo systemctl status print-web-update.path
sudo journalctl -u print-web-update.service -n 50
sudo /opt/print-web/deploy/update-from-release.sh --check
```
