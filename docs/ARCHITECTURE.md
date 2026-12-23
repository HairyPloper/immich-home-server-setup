# Architecture

## Services

[`../compose.yaml`](../compose.yaml) defines four services:

- **Immich Server** serves the web application and API on host port `2283`.
- **Immich Machine Learning** provides machine learning features to Immich.
- **Valkey** provides the Redis-compatible queue/cache service.
- **PostgreSQL** stores Immich application data.

The Immich server and machine learning image tags use `IMMICH_VERSION` from `.env`. Valkey and PostgreSQL use the image references in `compose.yaml`.

## Storage

The server's `/data` mount maps to `UPLOAD_LOCATION` on the host. The template sets this to `D:/immich_server/immich/library`. PostgreSQL data, model cache, and server cache each use named Docker volumes, with names configured by `DB_DATA_LOCATION`, `MODEL_CACHE_LOCATION`, and `SERVER_CACHE_LOCATION`.

Keep the `.env` file, personal media, database data, backups, runtime files, and credentials out of the repository. This configuration does not provide a backup or recovery process, remote access setup, or automated update workflow.

## Host environment

The documented target is Windows with Docker Desktop using its WSL 2 backend. The host must make the `D:` drive available to Docker Desktop for the default library path.
