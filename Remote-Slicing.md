# Remote Slicing

Print-Web supports offloading headless **OrcaSlicer** jobs to dedicated remote worker containers (`slicer-node`) running on separate Docker hosts, VMs, Proxmox LXCs, or Kubernetes clusters (`linux/amd64` and `linux/arm64`).

The Print-Web `backend` continues to handle STL orientation, bounding-box validation, profile flattening, and `.3mf` packaging, then dispatches the `.3mf` + flattened profiles over HTTP to a healthy remote `slicer-node` and streams back the resulting G-code.

---

## Routing Modes

Under **Admin > Settings > Remote Slicers** (Main Admin only), choose how Print-Web routes slice jobs:

| Mode | Behavior |
| :--- | :--- |
| `local` *(default)* | Slices exclusively using the OrcaSlicer binary inside the Print-Web `backend` container. |
| `remote_preferred` | Dispatches slices across enabled healthy remote nodes (load-balanced by available capacity, priority, and active count with automatic multi-node failover). Falls back to local OrcaSlicer if all remote nodes are offline or fail. |
| `remote_only` | Dispatches exclusively to remote nodes and fails with `SLICER_ERROR` if no healthy node succeeds (recommended when running the main server on a lightweight host such as a Raspberry Pi). |

When `remote_slicing_mode` is `remote_preferred` or `remote_only`, `SliceQueueManager` automatically scales background dispatch worker concurrency with the combined capacity of enabled online remote nodes.

---

## Option 1: Automated Interactive Installer (`install.sh`)

On any Linux host (`Debian`, `Ubuntu`, `Raspberry Pi OS 64-bit`, or `Fedora`/`RHEL`), run:

```bash
curl -fsSL https://raw.githubusercontent.com/yashTheBabyDragon/Print-Web/main/slicer-node/install.sh | sudo bash
```

The installer:

1. **Detects host hardware**: Reads total RAM (respecting `/proc/meminfo` and cgroup v1/v2 container limits), CPU cores, CPU architecture (`amd64`/`arm64`), disk space, and primary IP.
2. **Proposes a recommended layout** (reserving RAM for the host OS) and lets you accept it or choose **Manual setup**.
3. **Manual setup prompts** for:
   * Total RAM budget to allocate to slicing (e.g. `4G`, `2048M`)
   * Number of `slicer-node` containers (`1..32`)
   * RAM per container (prompted explicitly when creating more than 1 container, with OOM/budget guardrails)
   * Max parallel slices per container (`1..16`), starting host port (`8090+`, checked for conflicts), and node name prefix
4. **Configures authentication**: either **Auto-enroll** with an Enrollment Token or **Static Bearer tokens** (auto-generated `pwsn_...` or custom).
5. **Installs Docker Engine + Compose** if missing, writes `.env` (`chmod 600`) and `docker-compose.yml` atomically with proportional `mem_limit`, `shm_size`, and `/tmp` `tmpfs`, pulls `ghcr.io/yashthebabydragon/print-web-slicer-node`, starts the containers, and verifies `/health` on every node.

### Installer Flags

| Flag | Description |
| :--- | :--- |
| `--yes`, `-y` | Accept recommended sizing non-interactively |
| `--dir <path>` | Custom install directory (default `/opt/print-web-slicer`) |
| `--dry-run` | Detect hardware, run prompts, and generate `.env` + `docker-compose.yml` without requiring root or Docker |

---

## Option 2: Manual Docker Compose (`slicer-node/docker-compose.yml`)

### Static Bearer Token Mode

```bash
cd slicer-node
SLICER_NODE_API_TOKEN="$(openssl rand -hex 32)" \
SLICER_NODE_NAME="slice-worker-01" \
docker compose up -d
```

Then open **Admin > Settings > Remote Slicers** in Print-Web, click **Add slicer node**, and enter `http://<node-host>:8090` with the token. Alternatively, create the node in the Admin UI first and copy the generated one-time `pwsn_...` token and ready-to-run `docker run` command.

### Auto-Enrollment Mode

1. In **Admin > Settings > Remote Slicers**, create an **Enrollment Token** (optionally set **Max uses** and **Expiration hours**).
2. Start one or more nodes pointing to your Print-Web server:

```bash
cd slicer-node
SLICER_NODE_NAME="slice-worker-01" \
PRINT_WEB_SERVER_URL="https://printweb.example.edu" \
SLICER_NODE_ENROLLMENT_TOKEN="pwse_..." \
SLICER_NODE_ADVERTISE_URL="http://10.0.1.50:8090" \
docker compose up -d
```

Each node generates and persists its own `pwsn_...` API token (at `/var/lib/slicer-node/api_token`), registers via `POST /api/slicer-nodes/register`, and sends periodic load/version heartbeats to `POST /api/slicer-nodes/{node_id}/heartbeat`.

---

## Option 3: Kubernetes (`slicer-node/k8s/deployment.yaml`)

[`slicer-node/k8s/deployment.yaml`](https://github.com/yashTheBabyDragon/Print-Web/blob/main/slicer-node/k8s/deployment.yaml) provides a production `Secret`, `Deployment` (2 non-root replicas, `/tmp` `emptyDir`, `ALL` Linux capabilities dropped, `/health` liveness and readiness probes), and `ClusterIP` `Service` on port `8090`.

Update the Secret values (either `SLICER_NODE_API_TOKEN` or `PRINT_WEB_SERVER_URL` + `SLICER_NODE_ENROLLMENT_TOKEN` + `SLICER_NODE_ADVERTISE_URL`) and apply:

```bash
kubectl apply -f slicer-node/k8s/deployment.yaml
```

---

## Authentication & Admin Management

All remote slicer management endpoints require Main Admin (`require_super_admin`).

* **Per-node Bearer Tokens (`pwsn_...`)**: Verified in constant time (`hmac.compare_digest`). Tokens are hashed with SHA-256 for heartbeat validation, masked in all `GET` API responses, and only shown once on creation or **Rotate token**.
* **Enrollment Tokens (`pwse_...`)**: Time-limited, optionally usage-capped (`max_uses`), and revocable from **Admin > Settings > Remote Slicers**.
* **Live Testing & Health Polling**: Use **Test** on any node card to check latency, OrcaSlicer readiness/version, and token validity (`GET /api/v1/status`). The backend background poller also refreshes node status (`online`, `degraded`, `offline`) every `POLL_INTERVAL_SECONDS`.

---

## Node Configuration & API Reference

### Environment Variables

| Variable | Default | Description |
| :--- | :--- | :--- |
| `SLICER_NODE_NAME` | Hostname | Node identifier reported in status and response headers |
| `SLICER_NODE_API_TOKEN` | `""` | Static Bearer token protecting `/api/v1/*` |
| `SLICER_NODE_ALLOW_UNAUTHENTICATED` | `false` | Fail-closed unless `true` (local dev only) |
| `SLICER_NODE_MODE` | `orcaslicer` | `orcaslicer` or `mock` |
| `SLICER_NODE_REQUIRE_ORCA` | `true` (in `orcaslicer` mode) | Returns `503` on `/health` if OrcaSlicer probe fails |
| `ORCA_CLI_PATH` | `/usr/local/bin/orca-slicer-headless` | Path to OrcaSlicer CLI binary |
| `SLICER_NODE_MAX_CONCURRENCY` | `2` | Maximum parallel slices per container (`1..16`) |
| `SLICER_NODE_DEFAULT_TIMEOUT` | `180` | Default subprocess timeout in seconds (`10..600`) |
| `SLICER_NODE_MAX_UPLOAD_MB` | `200` | Maximum multipart upload size in MiB (`1..1024`) |
| `SLICER_NODE_PORT` | `8090` | Listening HTTP port |
| `PRINT_WEB_SERVER_URL` | `""` | Print-Web base URL for auto-enrollment |
| `SLICER_NODE_ENROLLMENT_TOKEN` | `""` | Enrollment token (`pwse_...`) |
| `SLICER_NODE_ADVERTISE_URL` | `""` | Reachable URL of this node advertised to Print-Web |
| `SLICER_NODE_PRIORITY` | `100` | Scheduling priority (`1..10000`, lower preferred) |
| `SLICER_NODE_HEARTBEAT_SECONDS` | `30` | Heartbeat interval in seconds (`5..300`) |
| `SLICER_NODE_TOKEN_FILE` | `None` | Path to persist auto-generated `pwsn_...` token |

### HTTP Endpoints

* `GET /health` *(unauthenticated)*: Liveness/readiness JSON for Docker and Kubernetes (`200` or `503` if OrcaSlicer is unavailable).
* `GET /api/v1/status` *(Bearer token)*: Detailed node metrics (`orca_version`, `active_slices`, `max_concurrency`, `total_slices_completed`, `total_slices_failed`, `cpu_count`).
* `POST /api/v1/slice` *(Bearer token, `multipart/form-data`)*: Accepts `model` (`.3mf`/`.stl`), optional `machine_profile`, `process_profile`, `filament_profiles`, and `timeout_seconds`; streams back raw G-code with `X-Slice-Duration-Ms`, `X-Slicer-Node-Name`, `X-Orca-Version`, and `X-Gcode-Filename`.
