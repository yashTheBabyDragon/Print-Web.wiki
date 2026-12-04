# Printers and OrcaSlicer

Print-Web separates slicing (handled by OrcaSlicer CLI inside the `backend` container, or offloaded to remote [`slicer-node`](https://github.com/yashTheBabyDragon/Print-Web/wiki/Remote-Slicing) workers) from printer queue execution (handled by FDM Monster over HTTP).

![Admin Printers and MMU tab](https://raw.githubusercontent.com/yashTheBabyDragon/GGPrint-Web/main/docs/images/admin-printers.png)

## 1. Add Printers

Open **Admin > Printers & Profiles** (requires `printers:create_delete`).

### Option A: Add from the Built-in OrcaSlicer Catalog

1. Click **Add printer** and choose **Orca Catalog** (or browse vendors directly).
2. Select a vendor and printer model. Print-Web reads the built-in OrcaSlicer machine and process definitions and imports the printer's cover image, build volume (`X × Y × Z mm`), and profiles automatically.
3. Under **FDM Monster link**, either select the matching FDM Monster printer or leave it as **Standalone (no FDM Monster)** if students should download `.gcode` files manually.
4. Click **Save**.

### Option B: Sync from FDM Monster or Add Manually

* Click **Sync FDM Monster** in **Printers & Profiles** to pull printers already registered in FDM Monster, then assign an **Orca machine profile** and **Default process profile** to each one.
* Or click **Add printer**, enter the printer name, **Firmware type** (Klipper, Marlin, PrusaLink, etc.), build volume, and select uploaded `.json` profiles manually.

## 2. Configure MMU Slots and FilamentAPI

1. On any printer card, toggle **MMU / Multi-filament** (`MMU enabled` vs `Single extruder`) and set the number of **Slots**.
2. Under **Loaded filaments per slot**, assign a filament from your library to each slot.
3. If you use FilamentAPI, enter the **FilamentAPI printer ID** (for example `klip` or `prusa-plahf0-4`) on the printer card and click **Sync filaments** (or let the background poller refresh slots every `POLL_INTERVAL_SECONDS`).

## 3. Manage Filaments and Slicer Profiles

![Admin Filaments tab](https://raw.githubusercontent.com/yashTheBabyDragon/GGPrint-Web/main/docs/images/filaments-profiles.png)

Open **Admin > Filaments** or **Admin > Printers & Profiles > OrcaSlicer Profiles** to manage filaments and slicer configs:

* Use **OrcaSlicer Catalog** in **Filaments** to browse built-in OrcaSlicer filament libraries (OrcaFilamentLibrary, Prusa, BBL, Polymaker) and import ready-to-slice profiles.
* Use **Import OrcaSlicer Filament** to upload `.json`, `.orca_filament`, or `.zip` filament bundles.
* Use **Import PrusaSlicer (.ini)** to upload PrusaSlicer `.ini` config bundles or `.zip` archives. Print-Web previews the contents so you can select which filaments, process profiles, and machine configs to convert to OrcaSlicer format.
* Use **Test slice** on **OrcaSlicer Profiles** to run a quick headless slice check against the selected profiles before students use them.

## 4. Customizing or Disabling Built-in OrcaSlicer

The backend Dockerfile extracts the official Linux OrcaSlicer AppImage into `/opt/orcaslicer-builtin` and wraps it with `xvfb-run` at `/usr/local/bin/orca-slicer-headless`.

* Pass `--build-arg INSTALL_ORCASLICER=false` when building locally to omit the built-in AppImage.
* Mount a host OrcaSlicer directory to `/opt/orcaslicer:ro` in `docker-compose.yml` to override the built-in binary.
* Run `docker compose exec backend print-web-cli check-health` to verify the active OrcaSlicer binary from the CLI.
