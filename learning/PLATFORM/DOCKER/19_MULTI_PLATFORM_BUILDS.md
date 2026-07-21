# 19 — Multi-Platform Builds

## Theory

### Why Multi-Platform?
- Apple Silicon (M1/M2/M3) is arm64; most servers are amd64
- AWS Graviton, Ampere — arm64 cloud instances (30-40% cheaper, same performance)
- IoT/Edge devices — arm32, arm64
- A single image tag that works everywhere = better developer experience

```
docker pull nginx:latest
# Docker automatically pulls the image for YOUR architecture
# The tag "latest" is actually a manifest list pointing to multiple arch-specific images
```

### Manifest Lists (Fat Manifests)

```bash
# Inspect what platforms an image supports
docker buildx imagetools inspect nginx:latest
# Lists: linux/amd64, linux/arm/v6, linux/arm/v7, linux/arm64/v8, linux/386, ...

# Pull for a specific platform
docker pull --platform linux/arm64 nginx:latest
```

### docker buildx

`buildx` is Docker's extended build client. It supports:
- Multi-platform builds
- BuildKit features (cache mounts, secrets, etc.)
- Multiple builder instances (local, remote, cloud)

```bash
# List builders
docker buildx ls

# Create a new builder (required for multi-platform)
docker buildx create --name mybuilder --driver docker-container --bootstrap
docker buildx use mybuilder

# Or create and use in one line
docker buildx create --use --name mybuilder

# Inspect builder capabilities
docker buildx inspect mybuilder
```

### Building Multi-Platform Images

```bash
# Build for multiple platforms and push to registry
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --tag myregistry.io/myapp:v1.0 \
  --push \
  .

# Build locally (single platform, load to local docker)
docker buildx build \
  --platform linux/amd64 \
  --load \
  -t myapp:local \
  .

# Note: --push and --load are mutually exclusive
# Can't --load multi-platform (local docker only holds one arch at a time)
```

### QEMU for Cross-Compilation Emulation

QEMU allows your amd64 machine to run arm64 builds by emulating the CPU:

```bash
# Install QEMU emulators (required for cross-platform on Linux)
docker run --privileged --rm tonistiigi/binfmt --install all

# Verify QEMU is set up
ls /proc/sys/fs/binfmt_misc/

# Now buildx can build for any platform via QEMU emulation
docker buildx build --platform linux/arm64,linux/arm/v7 --push -t myapp .
```

QEMU is slow — compiling a Go project for arm64 on amd64 via QEMU can take 5-10x longer. Use native builders for production CI.

### Native Multi-Node Builders

Set up a builder with nodes on multiple native machines:

```bash
# Create multi-node builder
docker buildx create \
  --name multi-node \
  --node amd64-node \
  --platform linux/amd64 \
  ssh://user@amd64-machine

docker buildx create \
  --name multi-node \
  --append \
  --node arm64-node \
  --platform linux/arm64 \
  ssh://user@arm64-machine

# Now builds run natively on each machine
docker buildx build --builder multi-node --platform linux/amd64,linux/arm64 --push -t myapp .
```

### Writing Cross-Platform Dockerfiles

Most Dockerfiles work as-is for multi-platform. But sometimes you need platform-specific logic:

```dockerfile
# syntax=docker/dockerfile:1
FROM --platform=$BUILDPLATFORM golang:1.22 AS builder
# $BUILDPLATFORM = the machine doing the building (e.g., linux/amd64)
# $TARGETPLATFORM = the target platform (e.g., linux/arm64)

ARG TARGETOS TARGETARCH
WORKDIR /src
COPY . .
# Cross-compile: GOOS/GOARCH from build args
RUN CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH go build -o /app/server .

FROM gcr.io/distroless/static-debian12
COPY --from=builder /app/server /server
ENTRYPOINT ["/server"]
```

Available build arguments:
- `BUILDPLATFORM` — where the build runs (e.g., `linux/amd64`)
- `BUILDOS`, `BUILDARCH` — components
- `TARGETPLATFORM` — where the image will run (e.g., `linux/arm64`)
- `TARGETOS`, `TARGETARCH`, `TARGETVARIANT`

### docker buildx bake

Bake is a higher-level build configuration:

```hcl
# docker-bake.hcl
group "default" {
  targets = ["app", "worker"]
}

target "app" {
  dockerfile = "Dockerfile"
  platforms = ["linux/amd64", "linux/arm64"]
  tags = ["myregistry.io/myapp:latest", "myregistry.io/myapp:v1.0"]
  cache-from = ["type=registry,ref=myregistry.io/myapp:buildcache"]
  cache-to   = ["type=registry,ref=myregistry.io/myapp:buildcache,mode=max"]
}

target "worker" {
  inherits = ["app"]
  dockerfile = "Dockerfile.worker"
  tags = ["myregistry.io/myworker:latest"]
}
```

```bash
docker buildx bake --push
```

### Cloud Builders (Docker Build Cloud)

Docker Inc offers hosted multi-platform builders:

```bash
# Set up Docker Build Cloud
docker buildx create --driver cloud <org>/<builder-name>
docker buildx use cloud-<org>-<builder-name>

# Build runs in the cloud with native amd64 + arm64 nodes
docker buildx build --platform linux/amd64,linux/arm64 --push -t myapp .
```

---

## Key Commands Reference

| Command | Purpose |
|---------|---------|
| `docker buildx create --use` | Create and activate builder |
| `docker buildx ls` | List builders |
| `docker buildx build --platform` | Multi-platform build |
| `docker buildx imagetools inspect` | Inspect manifest list |
| `docker buildx bake` | Build from bake file |
| `tonistiigi/binfmt --install all` | Install QEMU emulators |

---

## Lab Exercises

**Exercise 1**: Inspect multi-platform manifest.
```bash
docker buildx imagetools inspect python:3.12-slim
# Note all supported platforms — arm64, amd64, arm/v7, etc.
```

**Exercise 2**: Build a multi-platform image.
```bash
# Create a builder
docker buildx create --use --name mp-builder

# Install QEMU (Linux only)
docker run --privileged --rm tonistiigi/binfmt --install all

# Simple multi-platform Dockerfile
cat > /tmp/mp.Dockerfile << 'EOF'
FROM alpine
RUN arch
CMD ["sh", "-c", "echo Platform: $(uname -m)"]
EOF

# Build for both platforms (push required for multi-platform)
# If you don't have a registry, push to localhost:5000
docker run -d -p 5000:5000 registry:2

docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --push \
  -t localhost:5000/mp-test:v1.0 \
  -f /tmp/mp.Dockerfile \
  /tmp

# Inspect the result
docker buildx imagetools inspect localhost:5000/mp-test:v1.0

# Run platform-specific versions
docker run --rm --platform linux/amd64 localhost:5000/mp-test:v1.0
docker run --rm --platform linux/arm64 localhost:5000/mp-test:v1.0  # emulated via QEMU

docker rm -f $(docker ps -q --filter ancestor=registry:2)
```

**Exercise 3**: Cross-compile Go.
```bash
cat > /tmp/cross.Dockerfile << 'EOF'
# syntax=docker/dockerfile:1
FROM --platform=$BUILDPLATFORM golang:1.22-alpine AS builder
ARG TARGETOS TARGETARCH
WORKDIR /src
RUN echo 'package main; import "fmt"; func main() { fmt.Println("Hello from compiled binary") }' > main.go
RUN CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH go build -o /bin/hello .

FROM scratch
COPY --from=builder /bin/hello /hello
ENTRYPOINT ["/hello"]
EOF

docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --push \
  -t localhost:5000/go-cross:v1 \
  -f /tmp/cross.Dockerfile \
  /tmp

docker buildx imagetools inspect localhost:5000/go-cross:v1
```

---

## Gotchas / Traps
- `--load` only loads a single-platform image into the local Docker daemon. If you specify `--platform linux/amd64,linux/arm64` with `--load`, it fails. Use `--push` for multi-platform, or specify a single platform with `--load`.
- **QEMU is slow**. For any real CI/CD, use native builders (multi-node buildx or Docker Build Cloud) instead of QEMU emulation.
- Some base images don't support all platforms. Before building multi-platform, check that your `FROM` image has arm64 support: `docker buildx imagetools inspect base-image`.
- CGO and native C libraries break cross-compilation. `CGO_ENABLED=0` is required for pure Go cross-compile. For CGO dependencies, you need a cross-compiler toolchain.
- `--platform $BUILDPLATFORM` in the builder stage means the builder stage always runs natively (fast). Only the final stage targets the target platform. This is the correct pattern for Go cross-compilation.

## Next

→ [[20_BUILDKIT_ADVANCED]] — Cache mounts, secret mounts, SSH mounts, attestations
