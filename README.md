# Immich home server deployment

This repository contains a Docker Compose configuration and a safe environment template for running Immich at home. The Compose file defines the Immich server, machine learning service, Valkey, and PostgreSQL.

## Current status

The Compose stack and setup instructions are maintained here for a Windows host using Docker Desktop with the WSL 2 backend. This repository describes the deployment configuration; it does not establish whether containers are currently running on a particular machine. Backups, automated updates, remote access, and CI workflows are not implemented here.

## Requirements

- Windows with Docker Desktop installed and running, using the WSL 2 backend.
- Git and Docker Compose v2 (`docker compose`).

## Setup

1. Clone the repository and enter its directory:

   ```powershell
   git clone <repository-url> immich-home-server-setup
   Set-Location immich-home-server-setup
   ```

   Replace `<repository-url>` with this repository's clone URL.

2. Create your local environment file:

   ```powershell
   Copy-Item .env.example .env
   ```

3. Open `.env` in a text editor. Replace `REPLACE_WITH_A_UNIQUE_STRONG_PASSWORD` with a unique, strong database password. Keep the password in `.env` only; do not paste it into chat, documentation, or Git. Leave the other defaults as provided unless you intend to change them.

4. Validate the Compose configuration, then start the services:

   ```powershell
   docker compose config --quiet
   docker compose up -d
   ```

5. Open [http://localhost:2283](http://localhost:2283) in a browser and complete Immich's initial setup.

## Storage

The default storage root is `D:/immich_server`. Immich's original photo and video library is stored on the Windows host at `D:\immich_server\immich\library` and is mounted into the server container at `/data`. The PostgreSQL database and application caches use Docker-managed named volumes.

Make sure the `D:` drive is available to Docker Desktop. Personal media, database data, backups, runtime files, `.env`, and all secrets must stay out of Git. The repository's `.gitignore` excludes common local data and secret paths, but review `git status` before committing.

## Start and stop

Run these commands from the repository directory:

```powershell
docker compose stop
docker compose start
```

`stop` stops the services while retaining their data; `start` starts the existing services again. `docker compose ps` shows the Compose services' current status.

## Files

- [`compose.yaml`](compose.yaml) defines the Immich services and persistent volumes.
- [`.env.example`](.env.example) contains the environment variable template. Keep your local `.env` untracked.
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) describes the service and storage layout.
