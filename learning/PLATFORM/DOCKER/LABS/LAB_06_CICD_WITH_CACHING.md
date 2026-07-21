# Lab 06 — CI/CD Pipeline with Caching

Parent: [[00_LAB_INDEX]]
Prev: [[LAB_05_SECURITY_HARDENING]]
Next: [[LAB_07_MULTI_PLATFORM_BUILD]]

---

## What You'll Build

A complete GitHub Actions CI/CD pipeline that:
- Builds on every push + PR
- Uses registry cache (fast rebuilds, ~10s instead of ~90s)
- Runs tests in Docker Compose
- Scans for CVEs
- Signs images on merge to main
- Pushes to GitHub Container Registry (ghcr.io)

---

## Repository Setup

```bash
mkdir -p docker-lab-06 && cd docker-lab-06
git init
```

Project structure:
```
docker-lab-06/
├── .github/workflows/
│   ├── ci.yml          (test on PR)
│   └── cd.yml          (build+push on main)
├── app/
│   └── main.py
├── tests/
│   └── test_api.py
├── Dockerfile
├── compose.yaml
├── compose.ci.yaml
└── .dockerignore
```

---

## The Application

`app/main.py` — use the FastAPI app from Lab 01.

`tests/test_api.py`:
```python
import pytest
from fastapi.testclient import TestClient
import sys
sys.path.insert(0, "/app")

from app.main import app

@pytest.fixture
def client():
    return TestClient(app)

def test_root(client):
    r = client.get("/")
    assert r.status_code == 200
    assert "message" in r.json()

def test_health(client):
    r = client.get("/health")
    assert r.status_code == 200
    assert r.json()["status"] == "healthy"

def test_item_crud(client):
    r = client.get("/items/1")
    assert r.status_code == 200
```

---

## compose.ci.yaml (Test Pipeline)

```yaml
# Used only in CI — not for development
services:
  test:
    build:
      context: .
      target: test
    command: ["pytest", "tests/", "-v", "--tb=short", "--junit-xml=/reports/junit.xml"]
    environment:
      PYTHONUNBUFFERED: "1"
    volumes:
      - test-reports:/reports

volumes:
  test-reports:
```

Updated Dockerfile with test stage:
```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.12-slim AS base
WORKDIR /app
RUN addgroup --system --gid 1001 appgroup \
    && adduser --system --uid 1001 --gid 1001 --no-create-home appuser

FROM base AS deps
COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install -r requirements.txt

FROM deps AS test
COPY requirements-dev.txt .
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install -r requirements-dev.txt
COPY . .
CMD ["pytest", "tests/", "-v"]

FROM deps AS production
COPY --chown=appuser:appgroup app/ ./app/
USER 1001
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=10s --start-period=15s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## CI Workflow (Pull Requests)

`.github/workflows/ci.yml`:
```yaml
name: CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  test:
    name: Test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to registry (for cache access)
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Run tests
        run: |
          docker compose -f compose.ci.yaml up \
            --build \
            --abort-on-container-exit \
            --exit-code-from test
        env:
          DOCKER_BUILDKIT: 1

      - name: Upload test results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-results
          path: |
            **/junit.xml

      - name: Cleanup
        if: always()
        run: docker compose -f compose.ci.yaml down -v

  lint-dockerfile:
    name: Lint Dockerfile
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: hadolint/hadolint-action@v3.1.0
        with:
          dockerfile: Dockerfile
          failure-threshold: warning
```

---

## CD Workflow (Main Branch → Production)

`.github/workflows/cd.yml`:
```yaml
name: CD

on:
  push:
    branches: [main]
    tags: ['v*.*.*']

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build-and-push:
    name: Build, Scan, Sign, Push
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
      id-token: write    # for cosign keyless signing

    steps:
      - uses: actions/checkout@v4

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
            type=ref,event=branch
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=sha,prefix=sha-,format=short

      - name: Build and push
        id: build
        uses: docker/build-push-action@v5
        with:
          context: .
          target: production
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          # Registry cache: read from existing cache, write back
          cache-from: type=registry,ref=${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:buildcache
          cache-to: type=registry,ref=${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:buildcache,mode=max
          # GitHub Actions cache (secondary)
          # cache-from: type=gha
          # cache-to: type=gha,mode=max
          build-args: |
            GIT_SHA=${{ github.sha }}
            BUILD_DATE=${{ github.event.head_commit.timestamp }}

      - name: Scan for vulnerabilities
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}@${{ steps.build.outputs.digest }}
          format: 'sarif'
          output: 'trivy-results.sarif'
          severity: 'HIGH,CRITICAL'
          exit-code: '0'    # don't fail — just report (set to 1 to enforce)

      - name: Upload vulnerability report
        uses: github/codeql-action/upload-sarif@v3
        if: always()
        with:
          sarif_file: 'trivy-results.sarif'

      - name: Install cosign
        uses: sigstore/cosign-installer@v3

      - name: Sign image (keyless, using OIDC)
        run: |
          cosign sign --yes \
            ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}@${{ steps.build.outputs.digest }}

      - name: Verify signature
        run: |
          cosign verify \
            --certificate-identity-regexp='https://github.com/${{ github.repository }}' \
            --certificate-oidc-issuer='https://token.actions.githubusercontent.com' \
            ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}@${{ steps.build.outputs.digest }}

      - name: Output image reference
        run: |
          echo "### Image Published" >> $GITHUB_STEP_SUMMARY
          echo "**Image**: \`${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}\`" >> $GITHUB_STEP_SUMMARY
          echo "**Digest**: \`${{ steps.build.outputs.digest }}\`" >> $GITHUB_STEP_SUMMARY
          echo "**Tags**: ${{ steps.meta.outputs.tags }}" >> $GITHUB_STEP_SUMMARY
```

---

## Cache Comparison: With vs Without

| Scenario | First Build | Cached Build |
|----------|------------|-------------|
| No cache | ~90s | ~90s (always full) |
| Registry cache | ~90s | ~15s (layers reused) |
| GHA cache | ~90s | ~10s |
| Local buildx cache | ~90s | ~5s |

The cache-to/cache-from pattern saves 70-90% of build time on repeated runs.

---

## Makefile for Local Dev

```makefile
# Makefile
REGISTRY ?= ghcr.io
IMAGE_NAME ?= myorg/myapp
TAG ?= local

.PHONY: build test push clean

build:
	docker buildx build --target production -t $(IMAGE_NAME):$(TAG) --load .

test:
	docker compose -f compose.ci.yaml up --build --abort-on-container-exit --exit-code-from test
	docker compose -f compose.ci.yaml down -v

push: build
	docker tag $(IMAGE_NAME):$(TAG) $(REGISTRY)/$(IMAGE_NAME):$(TAG)
	docker push $(REGISTRY)/$(IMAGE_NAME):$(TAG)

scan:
	trivy image $(IMAGE_NAME):$(TAG)

clean:
	docker compose -f compose.ci.yaml down -v
	docker rmi $(IMAGE_NAME):$(TAG) 2>/dev/null || true
```

---

## Verification Checklist

- [ ] `make test` runs all tests and exits 0
- [ ] Second CI run is dramatically faster than first (cache working)
- [ ] Trivy scan results appear in GitHub Security tab (SARIF upload)
- [ ] Image appears in GHCR packages page
- [ ] `cosign verify` succeeds on pushed image
- [ ] PR runs `ci.yml` but not `cd.yml`
- [ ] Push to main runs both

→ [[LAB_07_MULTI_PLATFORM_BUILD]]
