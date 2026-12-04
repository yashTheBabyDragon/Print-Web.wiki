# Print-Web Documentation

Print-Web is a self-hosted 3D printing portal for schools, fablabs, and maker spaces. Students upload `.stl` models, position them on a 3D build plate, slice them on the server with OrcaSlicer, and send prints to FDM Monster within their assigned filament and time limits.

## Using Print-Web

* [Student Guide](https://github.com/yashTheBabyDragon/GGPrint-Web/wiki/Student-Guide) for account activation, 3D plate preparation, slicing, budgets, and approval requests
* [Teacher Guide](https://github.com/yashTheBabyDragon/GGPrint-Web/wiki/Teacher-Guide) for managing classes, enrolling students, adjusting quotas, and reviewing approvals
* [Troubleshooting](https://github.com/yashTheBabyDragon/GGPrint-Web/wiki/Troubleshooting) for resolving slicing, printer, budget, account, and updater errors

## Admin and Setup

* [Installation](https://github.com/yashTheBabyDragon/GGPrint-Web/wiki/Installation) for Docker Compose deployment, the Debian/Ubuntu installer, and the First-Run Setup Wizard
* [Configuration](https://github.com/yashTheBabyDragon/GGPrint-Web/wiki/Configuration) for environment variables, ports, CORS, volumes, and Admin settings
* [Printers and OrcaSlicer](https://github.com/yashTheBabyDragon/GGPrint-Web/wiki/Printers-and-OrcaSlicer) for adding printers, importing OrcaSlicer/PrusaSlicer profiles, configuring MMU slots, and syncing FilamentAPI
* [Remote Slicing](https://github.com/yashTheBabyDragon/Print-Web/wiki/Remote-Slicing) for offloading OrcaSlicer jobs to remote Docker or Kubernetes `slicer-node` workers with token auth and auto-enrollment
* [Users and Permissions](https://github.com/yashTheBabyDragon/GGPrint-Web/wiki/Users-and-Permissions) for roles, rank hierarchy, permission presets, and DA registration rules
* [Updating](https://github.com/yashTheBabyDragon/GGPrint-Web/wiki/Updating) for Web UI and CLI updates, PostgreSQL backups, and rollback behavior

## Contributing

* [Development](https://github.com/yashTheBabyDragon/GGPrint-Web/wiki/Development) for running the FastAPI backend and React frontend locally and understanding CI workflows

## Architecture

Print-Web runs as three Docker Compose services (`linux/amd64` and `linux/arm64`):

| Service | Image / Base | Role |
| :--- | :--- | :--- |
| `postgres` | `postgres:16-alpine` | Primary PostgreSQL database |
| `backend` | `ghcr.io/yashthebabydragon/print-web-backend` | FastAPI API, SQLAlchemy ORM, OrcaSlicer CLI runner, FDM Monster and FilamentAPI pollers |
| `frontend` | `ghcr.io/yashthebabydragon/print-web-frontend` | React, TypeScript, and Three.js web UI served by Nginx |
| `slicer-node` *(optional)* | `ghcr.io/yashthebabydragon/print-web-slicer-node` | Standalone remote OrcaSlicer worker container for multi-host or Kubernetes slicing |

## License

Print-Web's original source code, documentation, and assets are licensed under **CC BY-NC 4.0** (see [`LICENSE`](https://github.com/yashTheBabyDragon/GGPrint-Web/blob/main/LICENSE)). Third-party components, including OrcaSlicer (GNU AGPL-3.0), remain governed by their own licenses (see [`THIRD_PARTY_LICENSES.md`](https://github.com/yashTheBabyDragon/GGPrint-Web/blob/main/THIRD_PARTY_LICENSES.md)).
