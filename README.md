# Development Environment

This folder contains local/dev tooling (env, docker, proxy) to run the EMDC stack.

## Prerequisites
- Docker Desktop (or Docker Engine + Compose)
- Node 18+ (for frontend local dev)
- Python 3.10+ (if running backend outside Docker)

## Quick start (Docker)
1) Copy env example
```
cp development-environment/env.example development-environment/.env
```
Update values as needed (DB, proxy, hosts).

2) Start containers
```
docker compose up -d --build
```

3) Apply backend migrations (inside API container)
```
docker compose exec django-api python manage.py migrate
```

4) Access services
- Backend API: http://localhost:7004/
- (If using a proxy) Frontend reverse-proxy target: $PROXY_TARGET

## Environment variables (development-environment/.env)
See `env.example` for defaults:
```
POSTGRES_DB=emdc_docker_dev
POSTGRES_USER=emdc_docker
POSTGRES_PASSWORD=changeme
POSTGRES_PORT=5432
DEBUG=1
ALLOWED_HOSTS=*
PROXY_TARGET=http://django-api:7004
```

