# Docker Development Workspace

A containerized development and AI automation environment
running on Ubuntu.

## Services

| Service | Version | Purpose | Port |
|---|---|---|---|
| PostgreSQL | 18 | Database server | 5432 (internal) |
| n8n | 3.4.4 | Workflow automation | 5678 (localhost) |
| n8n Runners | 3.4.4 | JavaScript and Python execution | Internal |
| Ollama | Planned | Local AI models | TBD |
| Qdrant | Planned | Vector database | TBD |

## Architecture

All services communicate through a shared Docker bridge
network named dev-network.

- Native Docker Engine
- Docker Compose
- Persistent Docker volumes
- Automatic container restart
- External JavaScript and Python task runners
- OpenAI API integration
- Privileged AI sandbox disabled

## Workspace Structure

    docker-workspace/
    ├── .gitignore
    ├── README.md
    ├── postgres/
    │   ├── compose.yaml
    │   └── .env.example
    ├── n8n/
    │   ├── compose.yaml
    │   └── .env.example
    ├── ollama/
    └── qdrant/

## Common Commands

Run these commands from the appropriate service directory.

    docker compose up -d
    docker compose stop
    docker compose restart
    docker compose ps
    docker compose logs --tail=50

## Start All Services

    docker compose -f postgres/compose.yaml up -d
    docker compose -f n8n/compose.yaml up -d

## Monitor Resources

    docker ps
    docker stats
    docker system df
    docker network ls
    docker volume ls

## Access n8n

    http://localhost:5678

## Security

- Credentials are stored in local .env files.
- Credentials and backups are excluded from Git.
- PostgreSQL is not exposed to the physical network.
- n8n is accessible only through localhost.
- The privileged n8n sandbox is not deployed.
- Encryption keys must be backed up securely.

## Recovery Requirements

- Install native Docker Engine and Docker Compose.
- Create the shared network: docker network create dev-network
- Reconstruct .env files using the provided templates.
- Start PostgreSQL.
- Create the n8n database and database user.
- Start n8n and its external task runners.
- Restore database backups if recovering existing data.

Git preserves configuration, not database contents,
workflows, credentials, or Docker volumes.
