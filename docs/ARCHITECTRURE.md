cat > docs/ARCHITECTURE.md <<'EOF'
# Architecture

## Deployment Model

The project uses Docker Compose to deploy an independent Immich environment.

Docker Desktop with its WSL 2 backend is the initial target.

## Core Components

- Immich Server: Main application and API.
- Immich Machine Learning: Image analysis and recognition.
- PostgreSQL: Persistent application database.
- Redis-compatible service: Background queues and cache.

## Storage Principles

Application deployment files and persistent application data
must be separated.

The repository must never contain personal photos, videos,
database files or application secrets.

The PostgreSQL database will use Docker-managed persistent storage.

Photo and video storage will be configured separately.

## Reliability Principles

- Pin application image versions.
- Persist important application data.
- Back up both database and original media.
- Test recovery procedures.
- Avoid committing secrets.
EOF