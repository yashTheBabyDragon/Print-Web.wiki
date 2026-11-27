# Print-Web Documentation

Print-Web is a self-hosted 3D printing portal for schools, fablabs, and maker spaces. Students upload 3D models, slice them on the server with OrcaSlicer, and submit print jobs to teachers or lab technicians for approval before prints are sent to FDM Monster.

## Architecture

Print-Web runs as three Docker Compose services:

| Service | Image / Base | Role |
| :--- | :--- | :--- |
| `postgres` | `postgres:16-alpine` | Primary PostgreSQL database |
| `backend` | `ghcr.io/yashthebabydragon/print-web-backend` | FastAPI API, SQLAlchemy ORM, OrcaSlicer CLI runner, FDM Monster and FilamentAPI pollers |
| `frontend` | `ghcr.io/yashthebabydragon/print-web-frontend` | React, TypeScript, and Three.js web UI served by Nginx |

Pre-built container images are published on GitHub Container Registry (GHCR) for both `linux/amd64` and `linux/arm64`.

## Documentation

* [Installation](https://github.com/yashTheBabyDragon/GGPrint-Web/wiki/Installation)
* [Configuration](https://github.com/yashTheBabyDragon/GGPrint-Web/wiki/Configuration)
* [Updating](https://github.com/yashTheBabyDragon/GGPrint-Web/wiki/Updating)
* [Printers and OrcaSlicer](https://github.com/yashTheBabyDragon/GGPrint-Web/wiki/Printers-and-OrcaSlicer)
* [Users and Permissions](https://github.com/yashTheBabyDragon/GGPrint-Web/wiki/Users-and-Permissions)
* [Development](https://github.com/yashTheBabyDragon/GGPrint-Web/wiki/Development)

## License

Print-Web's original source code, documentation, and assets are licensed under **CC BY-NC 4.0** (see [`LICENSE`](https://github.com/yashTheBabyDragon/GGPrint-Web/blob/main/LICENSE)). Third-party components, including OrcaSlicer (GNU AGPL-3.0) and runtime dependencies, remain governed by their own licenses (see [`THIRD_PARTY_LICENSES.md`](https://github.com/yashTheBabyDragon/GGPrint-Web/blob/main/THIRD_PARTY_LICENSES.md)).
