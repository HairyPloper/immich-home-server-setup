# Immich Home Server Setup

A self-hosted photo and video management environment based on Immich
and Docker Compose.

The goal is to create a reproducible deployment that can be installed
on another machine using this repository.

## Project Goals

- Self-hosted Google Photos alternative.
- Automatic photo and video uploads.
- Photo organization, albums and sharing.
- Face recognition and smart search.
- Persistent and properly separated storage.
- Repeatable Docker deployments.
- Secure remote access.
- Automated backups and recovery.
- Controlled application updates.

## Target Environment

Initial development and deployment target:

- Windows
- Docker Desktop
- WSL 2 backend

Linux deployment compatibility is a future goal.

## Architecture

The initial deployment will consist of:

- Immich Server
- Immich Machine Learning
- PostgreSQL
- Redis-compatible cache and queue service

Additional services will be introduced when needed.

## Repository Structure

| Path | Purpose |
|---|---|
| compose.yaml | Docker Compose deployment |
| .env.example | Environment configuration template |
| docs/ | Project documentation |
| scripts/ | Installation and maintenance scripts |
| .github/workflows/ | GitHub automation |

## Important

This repository contains deployment configuration only.

Personal photos, videos, databases, application configuration
and credentials must never be committed to Git.

## Project Status

Currently in development.

See the documentation for installation, storage, backup
and maintenance instructions.
EOF