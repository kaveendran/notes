# Lab 07 — Multi-Platform Build and Push

Parent: [[00_LAB_INDEX]]
Prev: [[LAB_06_CICD_WITH_CACHING]]
Next: [[LAB_08_PRODUCTION_MONITORING]]

---

## What You'll Build

A single image tag (`myapp:v1.0`) that:
- Works natively on `linux/amd64` (Intel/AMD servers)
- Works natively on `linux/arm64` (AWS Graviton, Apple M1/M2)
- Is verified to be a proper manifest list
- Can be deployed to mixed-architecture clusters

---

## Setup

```bash
mkdir -p docker-lab-07 && cd docker-lab-07

# Set up buildx multi-platform builder
docker buildx create \
  --name lab07-builder \
  --driver docker-container \
  --bootstrap \
  --use

# Install QEMU emulators (Linux only)
docker run --privileged --rm tonistiigi/binfmt --install all

# Verify builder is ready
docker buildx ls
docker buildx inspect lab07-builder
```

---

## The Application

A Go HTTP server — Go is the best language for multi-platform because:
- `CGO_ENABLED=0` creates a true static binary
- No runtime dependencies
- Tiny final image

`main.go`:
```go
package main

import (
    "encoding/json"
    "fmt"
    "net/http"
    "os"
    "runtime"
    "time"
)

var startTime = time.Now()

func handler(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(map[string]any{
        "message":    "Multi-platform lab",
        "goos":       runtime.GOOS,
        "goarch":     runtime.GOARCH,
        "go_version": runtime.Version(),
        "hostname":   func() string { h, _ := os.Hostname(); return h }(),
        "uptime_s":   time.Since(startTime).Seconds(),
    })
}

func healthHandler(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintln(w, "ok")
}

func main() {
    port := os.Getenv("PORT")
    if port == "" { port = "8080" }
    
    http.HandleFunc("/", handler)
    http.HandleFunc("/health", healthHandler)
    
    fmt.Printf("Listening on :%s (arch: %s/%s)\n", port, runtime.GOOS, runtime.GOARCH)
    if err := http.ListenAndServe(":"+port, nil); err != nil {
        fmt.Fprintln(os.Stderr, err)
        os.Exit(1)
    }
}
```

```bash
go mod init multiplatform/server
```

---

## Multi-Platform Dockerfile

```dockerfile
# syntax=docker/dockerfile:1

# --- Build stage runs on BUILD platform (native, fast) ---
FROM --platform=$BUILDPLATFORM golang:1.22-alpine AS builder

WORKDIR /src

# Cache modules
COPY go.mod go.sum* ./
RUN --mount=type=cache,target=/go/pkg/mod \
    go mod download

COPY . .

# Build args injected by buildx
ARG TARGETOS
ARG TARGETARCH
ARG TARGETVARIANT

# Cross-compile for target platform
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 \
    GOOS=${TARGETOS} \
    GOARCH=${TARGETARCH} \
    GOARM=${TARGETVARIANT#v} \
    go build \
    -ldflags="-s -w -X main.buildTime=$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
    -trimpath \
    -o /bin/server \
    .

# --- Final stage: tiny, no tools ---
FROM gcr.io/distroless/static-debian12

COPY --from=builder /bin/server /server

EXPOSE 8080

ENTRYPOINT ["/server"]
```

---

## Build Scripts

### Build Locally (Single Platform, Load)

```bash
# Build for current platform
docker buildx build \
  --platform linux/amd64 \
  --target . \
  --load \
  -t mp-server:local .

docker run --rm -p 8080:8080 mp-server:local &
curl http://localhost:8080
kill %1
```

### Build Multi-Platform (Push Required)

```bash
# Start local registry for the lab
docker run -d --name lab07-registry -p 5000:5000 registry:2

# Build for both platforms and push
docker buildx build \
  --builder lab07-builder \
  --platform linux/amd64,linux/arm64 \
  --push \
  -t localhost:5000/mp-server:v1.0 \
  .

echo "Build complete — inspecting manifest..."
docker buildx imagetools inspect localhost:5000/mp-server:v1.0
```

Expected output:
```
Name:      localhost:5000/mp-server:v1.0
MediaType: application/vnd.oci.image.index.v1+json
Digest:    sha256:...

Manifests:
  Name:      localhost:5000/mp-server:v1.0@sha256:...
  MediaType: application/vnd.oci.image.manifest.v1+json
  Platform:  linux/amd64

  Name:      localhost:5000/mp-server:v1.0@sha256:...
  MediaType: application/vnd.oci.image.manifest.v1+json
  Platform:  linux/arm64
```

### Pull for Specific Platform

```bash
# Docker automatically pulls for your architecture
docker pull localhost:5000/mp-server:v1.0
docker run --rm localhost:5000/mp-server:v1.0 -- sh -c "echo done"

# Force specific platform
docker pull --platform linux/arm64 localhost:5000/mp-server:v1.0
docker run --rm --platform linux/arm64 localhost:5000/mp-server:v1.0
# QEMU emulates arm64 on your amd64 machine
```

---

## GitHub Actions Multi-Platform Pipeline

`.github/workflows/multiplatform.yml`:
```yaml
name: Multi-Platform Build

on:
  push:
    tags: ['v*']

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
      - uses: actions/checkout@v4

      - name: Set up QEMU
        uses: docker/setup-qemu-action@v3
        with:
          platforms: linux/amd64,linux/arm64

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to GHCR
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=sha,prefix=sha-

      - name: Build and push multi-platform
        uses: docker/build-push-action@v5
        with:
          context: .
          platforms: linux/amd64,linux/arm64
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          # SBOM and provenance attestations
          sbom: true
          provenance: true

      - name: Verify manifest
        run: |
          docker buildx imagetools inspect \
            ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ steps.meta.outputs.version }}
```

---

## Verification Tests

```bash
# 1. Verify manifest has both platforms
docker buildx imagetools inspect localhost:5000/mp-server:v1.0 | grep Platform

# 2. Run natively on current arch
docker run --rm localhost:5000/mp-server:v1.0
# curl http://localhost:8080 after starting
# Response shows goarch: amd64 (or arm64 on native machine)

# 3. Run via QEMU emulation
docker run --rm --platform linux/arm64 localhost:5000/mp-server:v1.0
# May be slower but should work

# 4. Check image size (should be tiny — distroless)
docker pull --platform linux/amd64 localhost:5000/mp-server:v1.0
docker images localhost:5000/mp-server:v1.0

# 5. Compare build times: QEMU vs native
time docker buildx build --platform linux/arm64 --load -t arm-local . 2>&1 | tail -3
```

---

## bake File for Production

`docker-bake.hcl`:
```hcl
variable "REGISTRY" { default = "localhost:5000" }
variable "TAG" { default = "latest" }

group "default" {
  targets = ["server"]
}

target "server" {
  context    = "."
  dockerfile = "Dockerfile"
  platforms  = ["linux/amd64", "linux/arm64"]
  tags = [
    "${REGISTRY}/mp-server:${TAG}",
    "${REGISTRY}/mp-server:latest"
  ]
  cache-from = ["type=registry,ref=${REGISTRY}/mp-server:buildcache"]
  cache-to   = ["type=registry,ref=${REGISTRY}/mp-server:buildcache,mode=max"]
  labels = {
    "org.opencontainers.image.title"   = "Multi-Platform Server"
    "org.opencontainers.image.version" = TAG
  }
}
```

```bash
TAG=v1.0 docker buildx bake --push
```

---

## Cleanup

```bash
docker rm -f lab07-registry
docker buildx rm lab07-builder
```

---

## Verification Checklist

- [ ] `docker buildx imagetools inspect` shows both `linux/amd64` and `linux/arm64` manifests
- [ ] Running with `--platform linux/arm64` works (via QEMU)
- [ ] Image size < 15MB for each platform
- [ ] `goarch` in the response matches the `--platform` flag used at `docker run`
- [ ] Bake file builds and pushes correctly

→ [[LAB_08_PRODUCTION_MONITORING]]
