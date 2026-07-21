# 08 — Image Optimization

## Theory

### Why Image Size Matters
- Smaller images pull faster (especially in CI/CD)
- Smaller attack surface (fewer packages = fewer CVEs)
- Lower network bandwidth cost in registries
- Faster container starts

### Multi-Stage Builds (The Most Important Pattern)

A single Dockerfile with multiple `FROM` stages. Build artifacts are copied from build stage into final lean stage. Build tools never end up in production image.

```dockerfile
# Stage 1: Build
FROM golang:1.22 AS builder
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o /app/server ./cmd/server

# Stage 2: Production (only the binary)
FROM gcr.io/distroless/static-debian12
COPY --from=builder /app/server /server
ENTRYPOINT ["/server"]
```

Result: 800MB build image → 8MB production image.

### Base Image Options (Smallest to Largest)

| Base | Size | What You Get | Use When |
|------|------|-------------|---------|
| `scratch` | 0 MB | Nothing — empty filesystem | Static binaries (Go, Rust) with no OS deps |
| `gcr.io/distroless/static` | ~2 MB | CA certs, tzdata only | Static Go/Rust binaries |
| `gcr.io/distroless/base` | ~20 MB | glibc + libssl | C/C++, dynamically linked Go |
| `gcr.io/distroless/python3` | ~50 MB | Python runtime, no pip/shell | Production Python apps |
| `alpine:3.19` | ~7 MB | musl libc + sh + package manager | Small but with shell access |
| `debian:bookworm-slim` | ~70 MB | Full Debian, no extras | When you need apt/bash |
| `ubuntu:22.04` | ~70 MB | Full Ubuntu | Most compatible |
| `python:3.12` | ~350 MB | Full Debian + Python + pip | Only acceptable in dev |
| `python:3.12-slim` | ~130 MB | Slim Debian + Python | Good starting point for Python |

### Distroless Images
Google's distroless images contain only your app and its runtime dependencies — no shell, no package manager, no utils.

```dockerfile
FROM python:3.12-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --prefix=/install -r requirements.txt

FROM gcr.io/distroless/python3-debian12
COPY --from=builder /install /usr/local
COPY --from=builder /app /app
WORKDIR /app
CMD ["app.py"]
```

Benefits: no shell means no shell injection, smaller attack surface, fewer CVEs.
Drawback: can't `docker exec ... bash` into it for debugging. Use the `:debug` variant for that.

### Alpine Considerations

Alpine uses **musl libc** instead of glibc. Most Python packages have pre-built glibc wheels — on Alpine, pip has to compile from source (slow, may fail).

```dockerfile
# Python on Alpine — often problematic
FROM python:3.12-alpine
RUN apk add --no-cache gcc musl-dev libffi-dev   # need build tools for many packages
RUN pip install cryptography   # compiles from source, slow

# Better for Python: debian-slim
FROM python:3.12-slim
```

Alpine works well for: Go (static binaries), Node.js (v8 is available pre-built), simple shell scripts.

### Layer Reduction Techniques

```dockerfile
# Bad: many layers
RUN apt-get update
RUN apt-get install -y curl
RUN apt-get install -y git
RUN curl https://example.com/tool -o /usr/local/bin/tool
RUN chmod +x /usr/local/bin/tool

# Good: one layer, cleanup included
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
       curl \
       git \
    && curl https://example.com/tool -o /usr/local/bin/tool \
    && chmod +x /usr/local/bin/tool \
    && rm -rf /var/lib/apt/lists/*
```

The `rm -rf /var/lib/apt/lists/*` MUST be in the same `RUN` as the install, or it creates a new layer and the old apt cache layer is still in the image.

### Dependency Caching Pattern

```dockerfile
# Python
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .

# Node.js
COPY package.json package-lock.json ./
RUN npm ci --only=production
COPY . .

# Go
COPY go.mod go.sum ./
RUN go mod download
COPY . .
```

This means `npm ci` (or `pip install`) only re-runs when dependencies change, not on every code change.

### Dive — Inspect Image Layers

```bash
# Install dive
curl -fsSL https://raw.githubusercontent.com/wagoodman/dive/main/install.sh | bash

# Analyze image
dive myimage:latest
# Shows: each layer, what changed, wasted space, efficiency score
```

### BuildKit Cache Mounts (for CI speed)

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.12-slim
WORKDIR /app

# Cache mount: pip's HTTP cache persists between builds
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install -r requirements.txt

# Cache mount: apt cache
RUN --mount=type=cache,target=/var/cache/apt \
    apt-get update && apt-get install -y curl
```

BuildKit cache mounts are not stored in the image — they're external caches on the build machine.

---

## Key Techniques Reference

| Technique | Size Reduction | Complexity |
|-----------|---------------|------------|
| Multi-stage build | 80-95% | Low |
| Use slim/alpine base | 50-80% | Low |
| Use distroless | 70-90% | Medium |
| Combine RUN + cleanup | 10-30% | Low |
| Remove dev dependencies | 20-50% | Low |
| Use `scratch` (static only) | 99% | High |

---

## Lab Exercises

**Exercise 1**: Before/after multi-stage build.
```dockerfile
# Dockerfile.fat
FROM golang:1.22
WORKDIR /app
COPY . .
RUN go build -o server .
CMD ["/app/server"]
```
```dockerfile
# Dockerfile.slim
FROM golang:1.22 AS builder
WORKDIR /app
COPY . .
RUN CGO_ENABLED=0 go build -o server .

FROM scratch
COPY --from=builder /app/server /server
ENTRYPOINT ["/server"]
```
```bash
docker build -f Dockerfile.fat -t fat-app .
docker build -f Dockerfile.slim -t slim-app .
docker images | grep -E "fat-app|slim-app"
# Compare sizes — difference is dramatic
```

**Exercise 2**: Measure layer cleanup in-layer vs separate layer.
```dockerfile
# Dockerfile.noclean
FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y curl
RUN rm -rf /var/lib/apt/lists/*   # too late! New layer doesn't reduce previous layer

# Dockerfile.clean
FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y curl \
    && rm -rf /var/lib/apt/lists/*   # same layer — actually removes from image
```
```bash
docker build -f Dockerfile.noclean -t noclean .
docker build -f Dockerfile.clean -t clean .
docker images | grep -E "noclean|clean"
```

**Exercise 3**: Python with slim vs alpine.
```bash
time docker build -t py-slim --build-arg BASE=python:3.12-slim \
  -f- . << 'EOF'
FROM python:3.12-slim
RUN pip install cryptography requests
EOF

time docker build -t py-alpine --build-arg BASE=python:3.12-alpine \
  -f- . << 'EOF'
FROM python:3.12-alpine
RUN apk add --no-cache gcc musl-dev libffi-dev openssl-dev
RUN pip install cryptography requests
EOF

# Alpine takes much longer and final image may not be smaller!
```

---

## Gotchas / Traps
- Multi-stage `COPY --from=stage` only copies files you explicitly copy. Verify your binary runs in the final stage — test it.
- `scratch` has no `/etc/ssl/certs` — HTTPS calls will fail. Distroless includes CA certs. If using scratch for an app making HTTPS calls, you must COPY certs from the build stage.
- Alpine's musl libc doesn't behave identically to glibc. Some C extensions crash on Alpine. Test thoroughly.
- `RUN --mount=type=cache` is a BuildKit feature. It won't work without `DOCKER_BUILDKIT=1` or the `# syntax=docker/dockerfile:1` directive on old Docker versions.
- Removing a file in a later layer only hides it from the container view — the file still exists in the lower layer and contributes to image size. Multi-stage builds solve this properly.

## Next

→ [[09_REGISTRY]] — Pushing images, private registries, digests, tags
