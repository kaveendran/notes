# 10 — Docker Compose

## Theory

### What Is Docker Compose?
Docker Compose is a tool for defining and running **multi-container applications** using a YAML file. Instead of chaining `docker run` commands, you declare the full stack in `compose.yaml`.

```
compose.yaml → defines services, networks, volumes
docker compose up → starts the entire stack
docker compose down → stops and removes everything
```

Modern Docker ships Compose as a plugin: `docker compose` (no hyphen). The old `docker-compose` binary is deprecated.

### compose.yaml Structure

```yaml
# compose.yaml (or docker-compose.yml — both work)
name: myapp             # optional; defaults to directory name

services:               # containers
  web:
    ...
  db:
    ...

networks:               # custom networks
  frontend:
  backend:

volumes:                # named volumes
  db-data:
```

### Services — The Full Syntax

```yaml
services:
  web:
    image: nginx:1.25               # use pre-built image
    # OR
    build:
      context: ./frontend           # build from Dockerfile
      dockerfile: Dockerfile.prod
      args:
        NODE_ENV: production
      target: production            # multi-stage target

    container_name: my-web          # explicit name (avoid in scaled services)
    hostname: web-host

    ports:
      - "8080:80"                   # host:container
      - "127.0.0.1:8080:80"         # bind to localhost only
      - "443:443"

    environment:
      NODE_ENV: production
      DATABASE_URL: postgresql://db:5432/mydb

    env_file:
      - .env
      - .env.local                  # later file overrides earlier

    volumes:
      - ./src:/app/src              # bind mount
      - node_modules:/app/node_modules   # named volume (avoids host interference)
      - type: bind
        source: ./config
        target: /app/config
        read_only: true

    networks:
      - frontend
      - backend

    depends_on:
      db:
        condition: service_healthy  # wait for db healthcheck to pass
      redis:
        condition: service_started  # just wait for it to start

    restart: unless-stopped

    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s

    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
        reservations:
          memory: 256M

    command: ["python", "-m", "uvicorn", "app:app", "--host", "0.0.0.0"]
    entrypoint: ["/docker-entrypoint.sh"]

    user: "1000:1000"
    working_dir: /app
    read_only: true

    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

    labels:
      app.tier: frontend
      app.version: "1.0"
```

### Networks in Compose

```yaml
networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true     # no external internet access

  # Use existing network
  external-net:
    external: true
    name: my-existing-network
```

All services on the same user-defined network can reach each other by service name. Services on `frontend` cannot reach services on `backend` unless they're in both.

### Volumes in Compose

```yaml
volumes:
  db-data:                    # Docker-managed, persists
  redis-data:
    driver: local
  nfs-data:
    driver: local
    driver_opts:
      type: nfs
      o: addr=192.168.1.100,rw
      device: ":/exports/data"
  external-vol:
    external: true            # must already exist
    name: my-existing-volume
```

### Core Commands

```bash
docker compose up                     # start all services (foreground)
docker compose up -d                  # detached
docker compose up --build             # rebuild images before starting
docker compose up web db              # start specific services only

docker compose down                   # stop + remove containers + networks
docker compose down -v                # also remove volumes
docker compose down --rmi all         # also remove images

docker compose ps                     # list service status
docker compose logs                   # all service logs
docker compose logs web               # specific service
docker compose logs -f web            # follow
docker compose logs --tail 50

docker compose exec web bash          # shell into service
docker compose run --rm web pytest    # one-off command in new container

docker compose restart web            # restart specific service
docker compose stop                   # stop without removing
docker compose start                  # start stopped services

docker compose pull                   # pull all images
docker compose build                  # build all images
docker compose build web              # build specific service

docker compose config                 # validate and show merged config
docker compose top                    # show running processes
docker compose port web 80            # show host port for web:80
```

### Environment Variable Precedence (highest to lowest)

```
1. Compose CLI flag: docker compose --env-file .env.prod up
2. Shell environment variables
3. .env file in the project directory
4. env_file in compose.yaml
5. environment: in compose.yaml
```

### Variable Substitution in compose.yaml

```yaml
services:
  web:
    image: myapp:${TAG:-latest}         # ${VAR:-default}
    environment:
      PORT: ${APP_PORT:-8080}
```

`.env` file:
```env
TAG=v1.2.3
APP_PORT=9000
```

---

## Key Commands Reference

| Command | Purpose |
|---------|---------|
| `docker compose up -d` | Start stack detached |
| `docker compose down -v` | Stop + remove volumes |
| `docker compose logs -f` | Follow all logs |
| `docker compose exec svc cmd` | Run in existing container |
| `docker compose run --rm svc cmd` | Run in new throwaway container |
| `docker compose config` | Validate compose file |
| `docker compose ps` | Service status |

---

## Lab Exercises

**Exercise 1**: Basic three-service stack.
```yaml
# compose.yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    depends_on:
      - api
    networks:
      - frontend

  api:
    image: kennethreitz/httpbin
    networks:
      - frontend
      - backend

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: mydb
    volumes:
      - db-data:/var/lib/postgresql/data
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

networks:
  frontend:
  backend:

volumes:
  db-data:
```
```bash
docker compose up -d
docker compose ps
docker compose logs db
curl http://localhost:8080
docker compose down -v
```

**Exercise 2**: depends_on with healthcheck.
```bash
# Modify the compose above: make api depend on db with service_healthy
# Start the stack and watch the order:
docker compose up --no-start   # create containers without starting
docker compose start db        # start db first
docker compose logs db -f &    # watch db logs
docker compose start api       # api starts only when db is healthy
```

**Exercise 3**: Env files and variable substitution.
```bash
echo "DB_PASS=supersecret" > .env
docker compose config   # see how variables are substituted in the final config
```

---

## Gotchas / Traps
- `depends_on` without `condition: service_healthy` only waits for the container to **start** — not for the application inside to be ready. Your app will often crash-loop if it tries to connect to DB before it's ready. Use `condition: service_healthy` + a healthcheck.
- `docker compose down` does NOT remove volumes by default. Add `-v` explicitly when you want a clean slate.
- Service names in compose become DNS hostnames. Use underscore-free names (use hyphens or lowercase) — DNS doesn't like underscores.
- The `.env` file is automatically loaded from the project directory. If you have secrets in `.env`, add it to `.gitignore`. Always.
- `docker compose run web bash` creates a **new container** from the service config. `docker compose exec web bash` enters the **already-running** container. They're different.
- Port conflicts: if you run two compose projects both using port 5432, the second fails. Use different host ports or the `docker compose -p project2` flag to namespace the project.

## Next

→ [[11_COMPOSE_ADVANCED]] — Healthchecks, profiles, override files, secrets
