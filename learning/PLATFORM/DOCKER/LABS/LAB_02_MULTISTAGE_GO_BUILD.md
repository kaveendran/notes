# Lab 02 — Multi-Stage Go Build

Parent: [[00_LAB_INDEX]]
Prev: [[LAB_01_CONTAINERIZE_PYTHON_APP]]
Next: [[LAB_03_FULL_STACK_COMPOSE]]

---

## What You'll Build

A Go HTTP server containerized with a multi-stage build resulting in:
- Build stage: golang:1.22 (~800MB)
- Production image: distroless/static (~8MB)
- Zero shell in production (no attack surface)
- Static binary with no external dependencies

---

## Why This Matters

This is the canonical example of why multi-stage builds exist. A Go service has NO reason to ship its compiler, build tools, or OS packages in production. The binary is self-contained.

---

## Step 1: The Go Application

```bash
mkdir -p docker-lab-02 && cd docker-lab-02
go mod init dockerlab/server
```

`main.go`:
```go
package main

import (
    "encoding/json"
    "fmt"
    "log/slog"
    "net/http"
    "os"
    "time"
)

var startTime = time.Now()

type Response struct {
    Message   string  `json:"message"`
    Version   string  `json:"version"`
    Platform  string  `json:"platform"`
    UptimeSec float64 `json:"uptime_seconds,omitempty"`
    Status    string  `json:"status,omitempty"`
}

func jsonHandler(w http.ResponseWriter, data any) {
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(data)
}

func rootHandler(w http.ResponseWriter, r *http.Request) {
    slog.Info("request", "path", r.URL.Path, "method", r.Method)
    jsonHandler(w, Response{
        Message:  "Hello from Docker Lab 02",
        Version:  "1.0",
        Platform: fmt.Sprintf("%s/%s", os.Getenv("TARGETOS"), os.Getenv("TARGETARCH")),
    })
}

func healthHandler(w http.ResponseWriter, r *http.Request) {
    jsonHandler(w, Response{
        Status:    "healthy",
        UptimeSec: time.Since(startTime).Seconds(),
    })
}

func main() {
    port := os.Getenv("PORT")
    if port == "" {
        port = "8080"
    }

    mux := http.NewServeMux()
    mux.HandleFunc("/", rootHandler)
    mux.HandleFunc("/health", healthHandler)

    slog.Info("server starting", "port", port)
    if err := http.ListenAndServe(":"+port, mux); err != nil {
        slog.Error("server failed", "error", err)
        os.Exit(1)
    }
}
```

`main_test.go`:
```go
package main

import (
    "net/http"
    "net/http/httptest"
    "testing"
)

func TestRootHandler(t *testing.T) {
    req := httptest.NewRequest(http.MethodGet, "/", nil)
    w := httptest.NewRecorder()
    rootHandler(w, req)
    if w.Code != http.StatusOK {
        t.Errorf("expected 200, got %d", w.Code)
    }
}

func TestHealthHandler(t *testing.T) {
    req := httptest.NewRequest(http.MethodGet, "/health", nil)
    w := httptest.NewRecorder()
    healthHandler(w, req)
    if w.Code != http.StatusOK {
        t.Errorf("expected 200, got %d", w.Code)
    }
}
```

---

## Step 2: The Multi-Stage Dockerfile

```dockerfile
# syntax=docker/dockerfile:1

# ---- Builder Stage ----
# BUILDPLATFORM: the machine running the build (e.g., linux/amd64)
FROM --platform=$BUILDPLATFORM golang:1.22-alpine AS builder

WORKDIR /src

# Copy dependency files first — cached until go.mod changes
COPY go.mod go.sum* ./

# Download modules (cached until go.mod changes)
RUN --mount=type=cache,target=/go/pkg/mod \
    go mod download

# Copy source
COPY . .

# Build arguments for cross-compilation
ARG TARGETOS TARGETARCH

# Build static binary
# CGO_ENABLED=0: no C stdlib dependency = truly static
# -ldflags="-s -w": strip debug symbols (smaller binary)
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 \
    GOOS=$TARGETOS \
    GOARCH=$TARGETARCH \
    go build \
    -ldflags="-s -w" \
    -trimpath \
    -o /bin/server \
    .

# Run tests (on build platform)
RUN go test ./...

# ---- Production Stage ----
# gcr.io/distroless/static: only CA certs + tzdata. No shell, no libs.
FROM gcr.io/distroless/static-debian12 AS production

# Non-root user (distroless has uid 65532 "nonroot" built in)
USER nonroot:nonroot

# Copy only the binary
COPY --from=builder --chown=nonroot:nonroot /bin/server /server

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=5s --start-period=5s --retries=3 \
    CMD ["/server", "-health-check"]

ENTRYPOINT ["/server"]
```

Note: distroless `HEALTHCHECK` needs the binary itself to support a health check flag, or use a separate check tool. Simpler alternative: skip HEALTHCHECK in the Dockerfile and rely on orchestrator health probes.

Simplified without the health check binary flag:
```dockerfile
FROM gcr.io/distroless/static-debian12 AS production
USER nonroot:nonroot
COPY --from=builder --chown=nonroot:nonroot /bin/server /server
EXPOSE 8080
ENTRYPOINT ["/server"]
```

---

## Step 3: Build and Compare

```bash
# Build the fat image (just builder stage, for comparison)
docker build --target builder -t go-fat:v1.0 .

# Build the production image
docker build --target production -t go-server:v1.0 .

# Compare sizes
docker images | grep -E "go-fat|go-server"
# go-fat:     ~350MB
# go-server:  ~8MB

# Run the production server
docker run -d --name go-server -p 8080:8080 go-server:v1.0
curl http://localhost:8080
curl http://localhost:8080/health

# Verify: no shell (this should fail)
docker exec -it go-server sh   # "no such file or directory"
docker exec -it go-server bash # same

# Verify: non-root
docker inspect go-server --format '{{.Config.User}}'  # nonroot:nonroot

# Inspect image layers
docker history go-server:v1.0
# Only 3-4 layers — very minimal

# Image security scan
trivy image go-server:v1.0   # almost zero CVEs (no OS packages)

docker rm -f go-server
```

---

## Step 4: Multi-Platform Build

```bash
# Set up buildx
docker buildx create --use --name lab02-builder

# Install QEMU (Linux)
docker run --privileged --rm tonistiigi/binfmt --install all

# Build for both platforms
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --target production \
  -t localhost:5000/go-server:v1.0 \
  --push \
  .

# Inspect manifest
docker buildx imagetools inspect localhost:5000/go-server:v1.0
```

---

## Verification Checklist

- [ ] Production image < 15MB
- [ ] `docker exec go-server sh` fails (no shell)
- [ ] `docker exec go-server id` — wait, this also fails (no id binary). Inspect via: `docker inspect go-server --format '{{.Config.User}}'`
- [ ] `curl http://localhost:8080/health` returns `{"status":"healthy",...}`
- [ ] `docker history go-server:v1.0` shows no source code content
- [ ] `trivy image go-server:v1.0` shows minimal or zero critical CVEs
- [ ] Rebuild after changing `main.go` — only last layer rebuilds (Go cache preserved)

---

## Key Insight

The Go compiler and all build tools exist only in the `builder` stage. The `production` stage gets only the 6MB binary. This is the right way to ship compiled-language services.

→ [[LAB_03_FULL_STACK_COMPOSE]] — Build a real multi-service stack with Compose
