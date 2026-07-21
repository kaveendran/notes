# 12 — Development Workflows

## Theory

### The Core Dev Problem
In development you want:
1. Code changes reflect immediately (no rebuild)
2. Dependencies pre-installed in container (not on host)
3. Same environment as production
4. Fast iteration loop

### Bind Mount for Live Code Reload

The simplest approach: mount source code as a bind mount, use a dev server that watches for changes.

```yaml
# compose.yaml
services:
  api:
    build:
      context: .
      target: development       # multi-stage: use dev target
    volumes:
      - ./src:/app/src          # live code reload
      - deps:/app/node_modules  # node_modules from container, not host
    environment:
      NODE_ENV: development
    command: npm run dev        # dev server with --watch
    ports:
      - "3000:3000"

volumes:
  deps:                         # anonymous volume keeps container's node_modules
```

**Multi-stage Dockerfile for dev/prod**:
```dockerfile
# syntax=docker/dockerfile:1
FROM node:20-slim AS base
WORKDIR /app
COPY package*.json ./

FROM base AS development
RUN npm install                 # includes devDependencies
CMD ["npm", "run", "dev"]

FROM base AS production
RUN npm ci --only=production
COPY . .
RUN npm run build
CMD ["node", "dist/server.js"]
```

### Compose Watch Mode (Docker 2.22+)

`docker compose watch` automatically rebuilds and restarts services when files change:

```yaml
services:
  api:
    build: .
    develop:
      watch:
        - action: sync          # copy changed files into container (fast, no rebuild)
          path: ./src
          target: /app/src
        - action: rebuild       # full rebuild on these changes
          path: package.json
        - action: rebuild
          path: requirements.txt
        - action: sync+restart  # sync + restart container (no rebuild)
          path: ./config
          target: /app/config
```

```bash
docker compose watch            # starts watch mode
# Change any file in ./src → synced instantly to container
# Change package.json → full docker build triggered
```

This is the preferred approach over bind mounts for compiled languages.

### Python Development Pattern

```dockerfile
FROM python:3.12-slim AS base
WORKDIR /app

FROM base AS development
# Install deps (separated for cache)
COPY requirements*.txt ./
RUN pip install -r requirements.txt -r requirements-dev.txt
CMD ["uvicorn", "app.main:app", "--reload", "--host", "0.0.0.0", "--port", "8000"]
```

```yaml
services:
  api:
    build:
      context: .
      target: development
    volumes:
      - ./app:/app/app          # sync only app code
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: postgresql://postgres:secret@db:5432/mydb

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: secret
    ports:
      - "5432:5432"             # expose for local DB tools (DBeaver, etc.)
    volumes:
      - db-data:/var/lib/postgresql/data

volumes:
  db-data:
```

### Using Compose for One-Off Tasks

```bash
# Run tests
docker compose run --rm api pytest tests/

# Database migrations
docker compose run --rm api python manage.py migrate

# Open a REPL
docker compose run --rm api python

# Build assets
docker compose run --rm frontend npm run build

# Database shell
docker compose exec db psql -U postgres mydb
```

### The node_modules Volume Trick

Without this trick, bind-mounting `.` overwrites container's `node_modules` with host's (possibly missing or different platform):

```yaml
volumes:
  - .:/app                      # mount everything
  - /app/node_modules           # anonymous volume SHADOWS host's node_modules
```

The anonymous volume path takes precedence over the bind mount for that directory. Container's node_modules is preserved.

### Init Containers Pattern

```yaml
services:
  db-migrate:
    image: myapp:latest
    command: python manage.py migrate
    depends_on:
      db:
        condition: service_healthy
    restart: "no"               # run once and exit

  api:
    image: myapp:latest
    depends_on:
      db-migrate:
        condition: service_completed_successfully
```

### Docker Compose for CI/CD

```yaml
# compose.ci.yaml
services:
  test:
    build:
      context: .
      target: test
    environment:
      DATABASE_URL: postgresql://postgres:ci@db:5432/test_db
    command: pytest --junitxml=test-results.xml
    volumes:
      - ./test-results:/app/test-results
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: ci
      POSTGRES_DB: test_db
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 3s
      retries: 5
```

```bash
# In CI pipeline:
docker compose -f compose.ci.yaml up --abort-on-container-exit --exit-code-from test
docker compose -f compose.ci.yaml down -v
```

`--abort-on-container-exit`: stop all services when any service exits.
`--exit-code-from test`: CI fails/passes based on the test service's exit code.

---

## Key Patterns Reference

| Pattern | Use When |
|---------|---------|
| Bind mount + dev server | Interpreted languages (Python, Node, Ruby) |
| Compose watch sync | Compiled langs that have fast reload |
| Compose watch rebuild | When deps change triggers full rebuild |
| node_modules volume trick | Any Node project with bind mount |
| `docker compose run --rm` | One-off commands (migrations, tests) |
| `--abort-on-container-exit` | CI test pipelines |

---

## Lab Exercises

**Exercise 1**: Live reload Python app.
```bash
mkdir -p dev-test/app && cd dev-test

cat > app/main.py << 'EOF'
from fastapi import FastAPI
app = FastAPI()

@app.get("/")
def root():
    return {"message": "Hello version 1"}
EOF

cat > requirements.txt << 'EOF'
fastapi==0.110.0
uvicorn==0.29.0
EOF

cat > Dockerfile << 'EOF'
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
CMD ["uvicorn", "app.main:app", "--reload", "--host", "0.0.0.0", "--port", "8000"]
EOF

cat > compose.yaml << 'EOF'
services:
  api:
    build: .
    ports:
      - "8000:8000"
    volumes:
      - ./app:/app/app
EOF

docker compose up -d
curl http://localhost:8000
# Edit app/main.py — change "Hello version 1" to "Hello version 2"
# Wait 1 second
curl http://localhost:8000   # reflects change without rebuild
docker compose down
cd ..
```

**Exercise 2**: CI pipeline with Compose.
```bash
cat > compose.ci.yaml << 'EOF'
services:
  tests:
    image: python:3.12-slim
    command: sh -c "pip install pytest && pytest /tests -v"
    volumes:
      - ./tests:/tests

  dummy-test:
    image: alpine
    command: sh -c "exit 0"
EOF

mkdir tests
cat > tests/test_basic.py << 'EOF'
def test_pass(): assert 1 + 1 == 2
def test_also_pass(): assert "hello" == "hello"
EOF

docker compose -f compose.ci.yaml run --rm tests
echo "Exit code: $?"
docker compose -f compose.ci.yaml down
rm -rf tests compose.ci.yaml
```

---

## Gotchas / Traps
- Bind mounts on **Docker Desktop (Mac/Windows)** are slow for large directories. Use named volumes for `node_modules` and any heavy dependency directories. The `node_modules` volume trick is essential on Mac.
- `--reload` flags in dev servers watch the container filesystem. If you use bind mounts, changes propagate; if you forget the bind mount, no reload happens.
- `docker compose run --rm` starts a **new container** with the same config. It doesn't share state with the running `api` container. Good for one-off tasks; use `exec` if you need the same running instance.
- `--abort-on-container-exit` in CI stops all containers when any exits. Make sure your test service exits with the right code (0 = pass, non-zero = fail).
- `docker compose watch` requires Docker Desktop ≥ 4.24 or Docker Engine ≥ 25 with Compose plugin ≥ 2.22. Check version before using.

## Next

→ [[13_CONTAINER_SECURITY]] — Capabilities, seccomp, AppArmor, non-root, read-only filesystem
