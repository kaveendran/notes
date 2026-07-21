# 20 — BuildKit Advanced

## Theory

### What Is BuildKit?
BuildKit is Docker's next-generation build engine, replacing the classic builder. It's default since Docker 23.0.

Key advantages:
- **Parallel builds**: independent stages build concurrently
- **Cache mounts**: persistent caches between builds (not in image)
- **Secret mounts**: secrets available during build, not in image
- **SSH mounts**: forward SSH agent into build (private git repos)
- **Lazy evaluation**: only builds stages actually needed
- **Garbage collection**: automatic cache cleanup

```bash
# Verify BuildKit is default
docker buildx version

# Explicitly enable (older Docker)
DOCKER_BUILDKIT=1 docker build .
```

### Dockerfile Frontend Syntax

BuildKit uses a frontend parser. Enable extended syntax:
```dockerfile
# syntax=docker/dockerfile:1
# or pin to specific version:
# syntax=docker/dockerfile:1.7
```

This line must be the **first line** of the Dockerfile. It tells BuildKit which parser to use.

### Cache Mounts

Cache mounts persist between builds but are NOT stored in the final image:

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.12-slim

# Pip cache: avoids re-downloading packages
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install -r requirements.txt

# Apt cache: avoids re-downloading apt packages
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y curl

# npm cache
RUN --mount=type=cache,target=/root/.npm \
    npm ci --prefer-offline

# Go module cache
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    go build ./...

# Maven cache
RUN --mount=type=cache,target=/root/.m2 \
    mvn package -DskipTests
```

Cache sharing modes:
- `sharing=shared` (default): multiple builds can use simultaneously
- `sharing=locked`: one build at a time (for package managers that don't support parallel)
- `sharing=private`: each build gets its own cache

### Secret Mounts

Secrets available only during RUN — never in image layers:

```dockerfile
# syntax=docker/dockerfile:1
FROM node:20-slim AS builder

# npm private registry token
RUN --mount=type=secret,id=npm_token \
    npm config set //registry.npmjs.org/:_authToken "$(cat /run/secrets/npm_token)" \
    && npm ci \
    && npm config delete //registry.npmjs.org/:_authToken

# pip private PyPI
RUN --mount=type=secret,id=pip_token \
    pip install \
    --extra-index-url "https://$(cat /run/secrets/pip_token)@mypypi.example.com/simple" \
    -r requirements.txt

# Generic secret usage
RUN --mount=type=secret,id=mysecret,target=/my/secret/path \
    ./build-with-secret.sh
```

```bash
# Pass secret at build time
docker buildx build \
  --secret id=npm_token,src=~/.npmtoken \
  --secret id=pip_token,env=PIP_TOKEN \
  -t myapp .
```

Secret sources:
- `src=<file>` — read from file
- `env=<VAR>` — read from environment variable

### SSH Agent Forwarding

Build stages that need SSH access (e.g., cloning private Git repos):

```dockerfile
# syntax=docker/dockerfile:1
FROM golang:1.22

# Forward SSH agent to clone private repo
RUN --mount=type=ssh \
    git clone git@github.com:myorg/private-repo.git /app

RUN cd /app && go build ./...
```

```bash
# Start SSH agent
eval $(ssh-agent)
ssh-add ~/.ssh/id_rsa

# Build with SSH forwarding
docker buildx build --ssh default -t myapp .
# Or specify key:
docker buildx build --ssh myssh=~/.ssh/id_rsa -t myapp .
```

### Bind Mounts in RUN

Mount host files into a RUN step (read-only, not copied to image):

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.12-slim

# Mount requirements.txt without COPY — not in image, no layer
RUN --mount=type=bind,source=requirements.txt,target=/tmp/requirements.txt \
    pip install -r /tmp/requirements.txt

COPY . /app
```

Useful when you want to use a file for the build but don't want it in the image.

### Parallel Multi-Stage Builds

BuildKit automatically parallelizes independent stages:

```dockerfile
# syntax=docker/dockerfile:1

# These two stages build IN PARALLEL
FROM node:20 AS frontend-builder
WORKDIR /frontend
COPY frontend/package*.json ./
RUN npm ci
COPY frontend/ .
RUN npm run build

FROM python:3.12 AS backend-builder
WORKDIR /backend
COPY backend/requirements.txt .
RUN pip install -r requirements.txt
COPY backend/ .
RUN python setup.py build

# Final stage depends on both — waits for both to complete
FROM nginx:alpine
COPY --from=frontend-builder /frontend/dist /usr/share/nginx/html
COPY --from=backend-builder /backend/dist/api /app/api
```

Classic builder: sequential. BuildKit: parallel. Significant time savings.

### Here-Documents in Dockerfile (Dockerfile 1.4+)

```dockerfile
# syntax=docker/dockerfile:1.4
FROM alpine

# Multi-line shell script without \ continuations
RUN <<EOF
  apk add --no-cache curl
  curl -fsSL https://example.com/install.sh | sh
  rm -rf /var/cache/apk/*
EOF

# Create files inline
COPY <<EOF /app/config.json
{
  "environment": "production",
  "debug": false
}
EOF
```

### Build Contexts

BuildKit supports multiple named build contexts:

```dockerfile
# syntax=docker/dockerfile:1
FROM context-name AS source   # use a named context
FROM scratch
COPY --from=source . .
```

```bash
# Named contexts: directory, image, URL, git repo
docker buildx build \
  --build-context mycode=./src \
  --build-context baseimage=docker-image://python:3.12 \
  -t myapp .
```

### BuildKit Cache Export/Import (Registry Cache)

```bash
# Export cache to registry (for CI)
docker buildx build \
  --cache-from type=registry,ref=myregistry.io/myapp:buildcache \
  --cache-to   type=registry,ref=myregistry.io/myapp:buildcache,mode=max \
  --push \
  -t myregistry.io/myapp:latest .

# mode=max: cache all layers (more storage, better cache hits)
# mode=min: cache only final layer (default, less storage)
```

Other cache backends:
- `type=local,src=/path,dest=/path` — local directory
- `type=gha` — GitHub Actions cache
- `type=s3,bucket=...` — AWS S3
- `type=azblob,...` — Azure Blob

---

## Key Features Reference

| Feature | Syntax | Purpose |
|---------|--------|---------|
| Cache mount | `--mount=type=cache,target=/path` | Speed up installs |
| Secret mount | `--mount=type=secret,id=name` | Build-time secrets |
| SSH mount | `--mount=type=ssh` | Private git/SSH access |
| Bind mount | `--mount=type=bind,source=file` | Use host file in RUN |
| Parallel stages | independent FROM stages | Speed |
| Registry cache | `--cache-from/--cache-to type=registry` | CI cache sharing |

---

## Lab Exercises

**Exercise 1**: Cache mount for pip.
```bash
# First build: downloads packages
cat > /tmp/bk-test.Dockerfile << 'EOF'
# syntax=docker/dockerfile:1
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install -r requirements.txt
COPY . .
EOF

echo "requests\nfastapi\nuvicorn" > /tmp/requirements.txt
time docker buildx build -f /tmp/bk-test.Dockerfile -t cache-test /tmp

# Second build: cache used, much faster
time docker buildx build -f /tmp/bk-test.Dockerfile -t cache-test /tmp

# Compare times — second should be seconds vs tens of seconds
```

**Exercise 2**: Secret mount at build time.
```bash
cat > /tmp/secret-build.Dockerfile << 'EOF'
# syntax=docker/dockerfile:1
FROM alpine
RUN --mount=type=secret,id=mysecret \
    echo "Secret is: $(cat /run/secrets/mysecret)" \
    && echo "Building with secret..." \
    && echo "done"
CMD ["echo", "no secret in the image"]
EOF

echo "my-build-secret-value" > /tmp/build.secret

docker buildx build \
  --secret id=mysecret,src=/tmp/build.secret \
  -f /tmp/secret-build.Dockerfile \
  -t secret-build-test \
  --load \
  /tmp

# Verify secret is NOT in image
docker history secret-build-test --no-trunc | grep "my-build-secret"   # should show nothing
docker run --rm secret-build-test
```

**Exercise 3**: Parallel stage timing.
```bash
cat > /tmp/parallel.Dockerfile << 'EOF'
# syntax=docker/dockerfile:1
FROM alpine AS stage-a
RUN sleep 5 && echo "stage A done"

FROM alpine AS stage-b
RUN sleep 5 && echo "stage B done"

FROM alpine
COPY --from=stage-a /etc/hostname /a-result
COPY --from=stage-b /etc/hostname /b-result
EOF

time docker buildx build -f /tmp/parallel.Dockerfile --load -t parallel-test /tmp
# Total time ≈ 5s (parallel), not 10s (sequential)
```

---

## Gotchas / Traps
- Cache mounts are **local to the builder**. They don't transfer between CI machines. For CI, use registry cache (`--cache-from/--cache-to type=registry`) instead.
- The `# syntax=...` directive must be the **absolute first line** — even before comments. A blank line before it breaks it.
- `--mount=type=secret` secrets are only available in the specific `RUN` instruction that mounts them. They're not environment variables and don't persist between `RUN` steps.
- SSH forwarding requires `ssh-agent` to be running and the key added. `ssh-add -l` must show the key. In CI, you need to set up the agent as part of the job.
- Cache mounts from `--mount=type=cache` are not in the image, so they also aren't in the build cache for `--cache-to/--cache-from`. They're builder-local only.
- Here-docs (`<<EOF`) require Dockerfile syntax 1.4+. Pin `# syntax=docker/dockerfile:1.4` or higher.

## Next

→ [[21_DOCKER_IN_CICD]] — GitHub Actions, layer caching, DinD vs socket mount
