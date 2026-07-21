# 07 — Dockerfile Deep Dive

## Theory

### Build Process Overview

```
docker build -t myapp:latest .
              ↑               ↑
              tag        build context (sent to daemon)

1. Docker daemon receives the build context (entire directory, minus .dockerignore)
2. Each instruction creates a new intermediate layer
3. Layers are cached — if instruction + context haven't changed, cached layer is reused
4. Final image = stack of all layers
```

### Every Dockerfile Instruction

#### FROM
```dockerfile
FROM ubuntu:22.04                 # specific tag
FROM ubuntu@sha256:abc...         # pin by digest (production)
FROM scratch                      # empty base (for static binaries)
FROM golang:1.22 AS builder       # named stage for multi-stage builds
```

#### RUN
```dockerfile
# Shell form (sh -c wraps command)
RUN apt-get update && apt-get install -y nginx

# Exec form (no shell, no shell expansion)
RUN ["/bin/sh", "-c", "apt-get update"]

# Best practice: combine into one RUN with && and \
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
       curl \
       nginx \
    && rm -rf /var/lib/apt/lists/*
```

Every `RUN` creates a new layer. Keep related installs in one `RUN` to minimize layers and keep cleanup in the same layer.

#### COPY and ADD
```dockerfile
COPY src/ /app/src/              # copy files from build context
COPY --chown=1000:1000 . /app/  # copy with ownership
COPY --from=builder /app/bin /usr/local/bin/  # copy from another stage

ADD archive.tar.gz /app/         # ADD auto-extracts tarballs
ADD https://example.com/file /   # ADD can fetch URLs (bad practice — no cache)
```

**Rule**: Use `COPY` by default. Use `ADD` only for tarball auto-extraction. Never use `ADD` for URLs — use `RUN curl` instead (and you can cache the layer).

#### WORKDIR
```dockerfile
WORKDIR /app           # creates dir if not exists, sets CWD for subsequent instructions
WORKDIR /app/subdir    # can stack; relative to previous WORKDIR
```

#### ENV and ARG
```dockerfile
# ENV: set in image, visible at runtime
ENV NODE_ENV=production
ENV PORT=3000 HOST=0.0.0.0    # multiple on one line

# ARG: only during build, NOT in final image
ARG VERSION=1.0
ARG BUILD_DATE

# Use ARG in build
RUN echo "Building version $VERSION on $BUILD_DATE"

# ARG can set defaults that can be overridden:
# docker build --build-arg VERSION=2.0 .
```

**Critical**: `ARG` values are not in the final image. `ENV` values ARE. Never put secrets in `ENV` — they're visible in `docker inspect`.

#### EXPOSE
```dockerfile
EXPOSE 8080        # documents which port the app uses
EXPOSE 8080/udp    # can specify protocol
```

`EXPOSE` is **documentation only** — it does NOT actually publish the port. You still need `-p` when running. But it helps tooling and `docker run -P` (publish all exposed ports to random hosts).

#### CMD and ENTRYPOINT
```dockerfile
# CMD: default command, easily overridden
CMD ["python", "app.py"]             # exec form (preferred)
CMD python app.py                     # shell form (sh -c wraps it, avoid)

# ENTRYPOINT: main process, harder to override (needs --entrypoint flag)
ENTRYPOINT ["python", "app.py"]

# The pattern: ENTRYPOINT = fixed binary, CMD = default arguments
ENTRYPOINT ["nginx"]
CMD ["-g", "daemon off;"]
# docker run myimage -g "daemon off; worker_processes 4;"  (overrides CMD only)
```

**Interaction table**:
| Dockerfile | Command on run | Result |
|-----------|----------------|--------|
| CMD ["x"] | (nothing) | runs x |
| CMD ["x"] | y | runs y (overrides) |
| ENTRYPOINT ["e"] CMD ["x"] | (nothing) | runs e x |
| ENTRYPOINT ["e"] CMD ["x"] | y | runs e y |
| ENTRYPOINT ["e"] CMD ["x"] | --entrypoint f + y | runs f y |

#### USER
```dockerfile
# Create a non-root user and switch to it
RUN addgroup --system --gid 1001 appgroup \
    && adduser --system --uid 1001 --gid 1001 appuser
USER 1001:1001

# Use numeric IDs (not names) for portability
```

#### HEALTHCHECK
```dockerfile
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:8080/health || exit 1

HEALTHCHECK NONE   # disable inherited healthcheck
```

#### LABEL
```dockerfile
LABEL maintainer="team@company.com"
LABEL version="1.0"
LABEL org.opencontainers.image.source="https://github.com/org/repo"
LABEL org.opencontainers.image.description="My application"
```

#### VOLUME
```dockerfile
VOLUME ["/app/data"]   # declares a mount point; Docker auto-creates anonymous volume
```

Avoid in most cases — it creates implicit anonymous volumes that are hard to manage. Be explicit with `-v` at runtime instead.

#### STOPSIGNAL
```dockerfile
STOPSIGNAL SIGTERM    # default
STOPSIGNAL SIGQUIT    # some apps (nginx) prefer SIGQUIT for graceful drain
```

#### SHELL
```dockerfile
SHELL ["/bin/bash", "-o", "pipefail", "-c"]
# Now shell-form RUN uses bash with pipefail
RUN curl https://example.com/install.sh | bash
```

### .dockerignore
Critical — controls what goes into the build context:

```dockerignore
# Exclude everything you don't need in the image
.git
.gitignore
*.md
tests/
docs/
.env
.env.*
node_modules/
__pycache__/
*.pyc
*.pyo
.pytest_cache/
dist/
build/
*.log
.DS_Store
Thumbs.db
```

Without `.dockerignore`, a large repo sends gigabytes to the daemon on every build. A good `.dockerignore` keeps context under 1MB.

### Layer Caching Rules
```
If instruction X changes → X and all subsequent layers are invalidated
If instruction X is unchanged → Docker reuses cached layer

Common mistakes that bust cache:
  COPY . .          ← any file change in . invalidates everything after
  RUN apt-get update   ← run before COPY to keep it cached longer

Best practice ordering (least → most likely to change):
  FROM
  RUN apt-get install (OS deps — rarely change)
  COPY requirements.txt (or package.json)
  RUN pip install (or npm install — changes when deps change)
  COPY . .          (your code — changes most often)
  CMD
```

---

## Key Commands Reference

| Instruction | Purpose |
|-------------|---------|
| `FROM ... AS name` | Multi-stage named stage |
| `RUN cmd1 && cmd2` | Combine into one layer |
| `COPY --from=stage` | Copy artifact from another stage |
| `ARG` | Build-time variable (not in image) |
| `ENV` | Runtime variable (in image) |
| `ENTRYPOINT + CMD` | Fixed binary + overridable args |
| `USER 1001` | Run as non-root |
| `HEALTHCHECK` | Container health probe |

---

## Lab Exercises

**Exercise 1**: Observe layer caching.
```dockerfile
# Create test/Dockerfile
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y curl
COPY requirements.txt .
RUN cat requirements.txt
COPY . .
CMD ["echo", "done"]
```
```bash
docker build -t cache-test .     # first build — all layers built
docker build -t cache-test .     # second build — all CACHED
# Now touch any file in the directory
echo "change" >> somefile.txt
docker build -t cache-test .     # COPY . . and after are rebuilt, RUN apt stays cached
```

**Exercise 2**: ARG vs ENV.
```dockerfile
FROM ubuntu:22.04
ARG BUILD_VERSION=1.0
ENV APP_VERSION=$BUILD_VERSION
RUN echo "Build arg: $BUILD_VERSION"
CMD echo "Runtime env: $APP_VERSION"
```
```bash
docker build --build-arg BUILD_VERSION=2.5 -t arg-test .
docker run --rm arg-test   # prints: Runtime env: 2.5
docker inspect arg-test | grep -A5 Env   # APP_VERSION=2.5 visible
# ARG is NOT in the image inspect — only ENV is
```

**Exercise 3**: ENTRYPOINT + CMD interaction.
```dockerfile
FROM ubuntu:22.04
ENTRYPOINT ["echo"]
CMD ["hello default"]
```
```bash
docker build -t echo-test .
docker run --rm echo-test              # "hello default"
docker run --rm echo-test "override"   # "override" (CMD replaced)
docker run --rm --entrypoint ls echo-test /etc   # entrypoint replaced
```

**Exercise 4**: .dockerignore impact.
```bash
mkdir build-context-test && cd build-context-test
dd if=/dev/zero of=bigfile.bin bs=1M count=100   # create 100MB file
cat > Dockerfile << 'EOF'
FROM alpine
COPY . /app
CMD ls /app
EOF
time docker build -t no-ignore .      # slow — sends 100MB to daemon

echo "bigfile.bin" > .dockerignore
time docker build -t with-ignore .    # fast — .dockerignore excludes 100MB
cd .. && rm -rf build-context-test
```

---

## Gotchas / Traps
- `RUN apt-get update` alone (without install in same layer) creates a cached update layer that gets stale. Always combine: `RUN apt-get update && apt-get install -y pkg`.
- Shell form `CMD python app.py` spawns: `sh -c "python app.py"`. Signals go to `sh`, which may not forward them to Python. Use exec form.
- `COPY . .` placed early in the Dockerfile busts cache on every code change, making every subsequent layer rebuild (including npm install). Always `COPY` dependency files first, install, then `COPY` source.
- `ENV` values are visible in `docker inspect` and `docker history`. Never store secrets as `ENV`.
- `EXPOSE` documents ports but doesn't publish them — a common misunderstanding.
- Adding a `USER` instruction late in the file doesn't undo root actions in earlier layers, but it does change the runtime user. Set it after all installs.

## Next

→ [[08_IMAGE_OPTIMIZATION]] — Multi-stage builds, distroless, reducing image size
