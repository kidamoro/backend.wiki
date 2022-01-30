# How to start database with docker compose:

## Prerequisites
- [docker](https://docs.docker.com/engine/install/)
- [docker-compose](https://docs.docker.com/compose/install/)
- [docker-vscode-extension](https://code.visualstudio.com/docs/containers/overview) (optional)

## How to start:
### Step 1: Set environment variables
```
# Database
DB_HOST=
DB_PORT=
DB_USER=
DB_NAME=
DB_PASSWORD=
DB_LOGGING=

# pgAdmin
PGADMIN_DEFAULT_EMAIL=
PGADMIN_DEFAULT_PASSWORD=
```

### Step 2: Open a terminal and execute the following command on the same directory level
```
docker-compose up
```

## Useful links:

https://code.visualstudio.com/docs/containers/overview#_docker-compose

