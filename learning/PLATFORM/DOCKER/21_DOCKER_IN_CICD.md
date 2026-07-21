# 21 — Docker in CI/CD

## Theory

### The CI Docker Problem
CI runners are ephemeral — they start fresh with no Docker cache. Every build downloads all base image layers and reinstalls all dependencies. This is slow.

Solutions:
1. Registry cache (`--cache-from/--cache-to`)
2. GitHub Actions cache + buildx
3. Remote builder (persistent cache on a machine)

### GitHub Actions: Full Docker CI Pipeline

```yaml
# .github/workflows/docker.yml
name: Docker Build and Push

on:
  push:
    branches: [main]
    tags: ['v*']
  pull_request:
    branches: [main]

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
      - name: Checkout
        uses: actions/checkout@v4

      # Set up buildx for multi-platform + advanced features
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      # Log in to registry
      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      # Generate metadata (tags + labels)
      - name: Extract Docker metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=ref,event=branch
            type=ref,event=pr
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=sha,prefix=sha-

      # Build and push with registry cache
      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: ${{ github.event_name != 'pull_request' }}
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          platforms: linux/amd64,linux/arm64
          cache-from: type=registry,ref=${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:buildcache
          cache-to: type=registry,ref=${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:buildcache,mode=max
          build-args: |
            BUILD_DATE=${{ github.event.head_commit.timestamp }}
            GIT_SHA=${{ github.sha }}

      # Security scan
      - name: Scan for vulnerabilities
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:sha-${{ github.sha }}
          format: 'sarif'
          output: 'trivy-results.sarif'

      - name: Upload scan results
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: 'trivy-results.sarif'
```

### GitHub Actions Cache (gha backend)

```yaml
- name: Build and push
  uses: docker/build-push-action@v5
  with:
    context: .
    push: true
    tags: myregistry.io/myapp:latest
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

`gha` cache = GitHub Actions cache (free, up to 10GB). Faster than registry cache for large images.

### CI Test Pipeline with Compose

```yaml
# .github/workflows/test.yml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run tests
        run: |
          docker compose -f compose.ci.yaml up \
            --abort-on-container-exit \
            --exit-code-from test
          
      - name: Cleanup
        if: always()
        run: docker compose -f compose.ci.yaml down -v
```

### Docker-in-Docker (DinD) vs Socket Mount

Two common approaches for running Docker commands inside a CI container:

**Option 1: Docker-in-Docker (DinD)**
```yaml
# GitLab CI example
build:
  image: docker:25
  services:
    - docker:25-dind
  variables:
    DOCKER_HOST: tcp://docker:2376
    DOCKER_TLS_CERTDIR: "/certs"
  script:
    - docker build -t myapp .
```

Pros: fully isolated, container can't affect host Docker
Cons: requires `--privileged` (security risk), slower (nested virtualization)

**Option 2: Socket Mount**
```yaml
# GitLab CI — mount host Docker socket
build:
  image: docker:25
  variables:
    DOCKER_HOST: unix:///var/run/docker.sock
  volumes:
    - /var/run/docker.sock:/var/run/docker.sock
  script:
    - docker build -t myapp .
```

Pros: faster (uses host Docker), no privilege escalation
Cons: full host Docker access (security risk) — container can break the host

**Option 3: Kaniko (Best for Security)**
Kaniko builds Docker images without Docker daemon or root access:

```yaml
# GitHub Actions with Kaniko
- name: Build with Kaniko
  uses: int128/kaniko-action@v1
  with:
    push: true
    tags: myregistry.io/myapp:latest
    cache: true
    cache-repository: myregistry.io/myapp/cache
```

```yaml
# GitLab CI with Kaniko
build:
  image:
    name: gcr.io/kaniko-project/executor:debug
    entrypoint: [""]
  script:
    - /kaniko/executor
      --context $CI_PROJECT_DIR
      --dockerfile $CI_PROJECT_DIR/Dockerfile
      --destination $CI_REGISTRY_IMAGE:$CI_COMMIT_TAG
  rules:
    - if: $CI_COMMIT_TAG
```

Kaniko doesn't need Docker daemon, doesn't need privileged mode. Works inside any container.

### Tagging Strategy in CI

```bash
# Good tagging for CI
GIT_SHA=$(git rev-parse --short HEAD)
BRANCH=$(git rev-parse --abbrev-ref HEAD | tr '/' '-')
TAG=$(git describe --tags --exact-match 2>/dev/null || echo "")

if [ -n "$TAG" ]; then
    FULL_TAG="$REGISTRY/$IMAGE:$TAG"    # v1.2.3
else
    FULL_TAG="$REGISTRY/$IMAGE:$BRANCH-$GIT_SHA"  # main-abc1234
fi
```

### Registry Cache Strategy

```
Pull request builds:
  --cache-from type=registry,ref=myregistry/myapp:buildcache-main
  --cache-to   (don't write — PRs shouldn't pollute main cache)

Main branch builds:
  --cache-from type=registry,ref=myregistry/myapp:buildcache-main
  --cache-to   type=registry,ref=myregistry/myapp:buildcache-main,mode=max
```

---

## Full Pipeline Reference

```
git push → trigger CI
          ↓
      checkout code
          ↓
      set up buildx
          ↓
      login to registry
          ↓
      build image (with cache)
          ↓
      run tests
          ↓
      scan for CVEs
          ↓
      push to registry (if main branch)
          ↓
      sign image (cosign)
          ↓
      update deployment
```

---

## Lab Exercises

**Exercise 1**: Build with registry cache locally.
```bash
# Set up a local registry
docker run -d -p 5000:5000 --name ci-registry registry:2

cat > /tmp/ci-test.Dockerfile << 'EOF'
FROM python:3.12-slim
RUN pip install requests   # takes time without cache
COPY . /app
CMD ["python", "/app/main.py"]
EOF

echo "print('hello')" > /tmp/main.py

# First build (no cache)
time docker buildx build \
  --cache-to type=registry,ref=localhost:5000/myapp:cache,mode=max \
  --load \
  -f /tmp/ci-test.Dockerfile \
  -t myapp:v1 \
  /tmp

# Second build (with cache)
time docker buildx build \
  --cache-from type=registry,ref=localhost:5000/myapp:cache \
  --cache-to type=registry,ref=localhost:5000/myapp:cache,mode=max \
  --load \
  -f /tmp/ci-test.Dockerfile \
  -t myapp:v2 \
  /tmp

# Second build should be dramatically faster
docker rm -f ci-registry
```

**Exercise 2**: Test pipeline with exit codes.
```bash
cat > /tmp/test-compose.yaml << 'EOF'
services:
  tests:
    image: python:3.12-slim
    command: python -c "
import sys
print('Running tests...')
print('Test 1: PASS')
print('Test 2: PASS')
sys.exit(0)  # change to exit(1) to see failure
"
EOF

docker compose -f /tmp/test-compose.yaml up --abort-on-container-exit --exit-code-from tests
echo "Pipeline result: $?"   # 0 = success, 1 = failure
docker compose -f /tmp/test-compose.yaml down
```

---

## Gotchas / Traps
- **Docker Hub rate limits in CI**: anonymous pulls in CI will hit rate limits fast. Always authenticate before pulling.
- `cache-to mode=max` caches ALL layers including intermediate stages. Costs more registry storage but gives better cache hits. Use it on main branch, not PRs.
- **Cache invalidation**: changing `FROM` or any `RUN` before a cached layer invalidates all subsequent cached layers. Structure Dockerfiles with cache in mind (least → most likely to change).
- **DinD vs socket**: neither is perfectly safe. Kaniko is the most secure option for untrusted CI environments.
- `--exit-code-from SERVICE` in Compose requires `--abort-on-container-exit`. Compose exits when the specified service exits and returns that service's exit code.
- `DOCKER_BUILDKIT=1` is default in modern Docker but not all CI images have modern Docker. Always check Docker version and set `DOCKER_BUILDKIT=1` explicitly in older CI environments.

## Next

→ [[22_INTERNALS_AND_DEBUGGING]] — containerd, runc, OCI, nsenter, deep debugging
