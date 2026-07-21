# 09 — Registry

## Theory

### What Is a Registry?
A registry is a storage and distribution system for Docker images. It implements the OCI Distribution Specification.

```
Registry
  └── Repository (e.g., myorg/myapp)
       ├── Tag (e.g., latest, v1.2.3, sha256:abc...)
       └── Manifest (points to layers)
```

### Fully Qualified Image References

```
[REGISTRY_HOST[:PORT]/][NAMESPACE/]REPOSITORY[:TAG|@DIGEST]

Examples:
  nginx                                    # implied: docker.io/library/nginx:latest
  myuser/myapp:v1.0                        # docker.io/myuser/myapp:v1.0
  ghcr.io/myorg/myapp:v1.0                # GitHub Container Registry
  123456789.dkr.ecr.us-east-1.amazonaws.com/myapp:latest  # AWS ECR
  registry.mycompany.com:5000/myapp:prod  # private registry
```

### Public Registries

| Registry | URL | Use |
|----------|-----|-----|
| Docker Hub | `docker.io` | Default; public images; rate-limited anonymous pulls |
| GitHub Container Registry | `ghcr.io` | Free for public repos; integrated with GitHub Actions |
| Google Artifact Registry | `*.pkg.dev` | GCP-native |
| AWS ECR | `*.ecr.amazonaws.com` | AWS-native |
| Azure Container Registry | `*.azurecr.io` | Azure-native |
| Quay.io | `quay.io` | RedHat; popular for open source |

### Authentication

```bash
# Docker Hub
docker login   # prompts for username + password/token
docker login --username myuser --password-stdin <<< "mypassword"

# GitHub Container Registry
echo $GITHUB_TOKEN | docker login ghcr.io -u USERNAME --password-stdin

# AWS ECR
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin \
  123456789.dkr.ecr.us-east-1.amazonaws.com

# Google Artifact Registry
gcloud auth configure-docker us-central1-docker.pkg.dev

# Credentials stored in ~/.docker/config.json
cat ~/.docker/config.json
```

### Tagging Strategy

```bash
# Semantic versioning
docker tag myapp:latest myregistry.io/myapp:1.2.3
docker tag myapp:latest myregistry.io/myapp:1.2
docker tag myapp:latest myregistry.io/myapp:1
docker tag myapp:latest myregistry.io/myapp:latest

# Immutable tags for traceability
docker tag myapp:latest myregistry.io/myapp:$(git rev-parse --short HEAD)
# myregistry.io/myapp:a3f8b2c — exact commit, truly immutable

# Never rely on :latest in production — it changes
```

### Push and Pull

```bash
# Push
docker push myregistry.io/myapp:v1.0

# Pull
docker pull myregistry.io/myapp:v1.0

# Pull all tags
docker pull --all-tags myregistry.io/myapp

# Pull by digest (immutable, verifiable)
docker pull myregistry.io/myapp@sha256:abc123...
```

### Running a Private Registry

```bash
# Local registry on port 5000
docker run -d \
  --name registry \
  --restart=always \
  -p 5000:5000 \
  -v /var/lib/registry:/var/lib/registry \
  registry:2

# Push to local registry
docker tag myapp localhost:5000/myapp:v1.0
docker push localhost:5000/myapp:v1.0

# Pull from local registry
docker pull localhost:5000/myapp:v1.0
```

For TLS (required for anything other than localhost):
```bash
# With self-signed cert
docker run -d \
  --name registry \
  -p 443:443 \
  -v /path/to/certs:/certs \
  -v /var/lib/registry:/var/lib/registry \
  -e REGISTRY_HTTP_ADDR=0.0.0.0:443 \
  -e REGISTRY_HTTP_TLS_CERTIFICATE=/certs/domain.crt \
  -e REGISTRY_HTTP_TLS_KEY=/certs/domain.key \
  registry:2
```

### Docker Hub Rate Limits
Docker Hub throttles anonymous pulls:
- Anonymous: 100 pulls/6 hours per IP
- Authenticated free: 200 pulls/6 hours
- Pro/Team: unlimited

In CI/CD, always authenticate before pulling to avoid hitting rate limits.

### Listing Registry Contents

```bash
# Via Docker API (for a local registry)
curl http://localhost:5000/v2/_catalog
curl http://localhost:5000/v2/myapp/tags/list

# Via docker CLI plugin (registry)
docker buildx imagetools inspect myregistry.io/myapp:v1.0

# List all tags of an image on Docker Hub
curl -s "https://registry.hub.docker.com/v2/repositories/library/nginx/tags?page_size=20" \
  | python3 -m json.tool | grep name
```

### Image Digests and Verification

```bash
# Get digest of a remote image without pulling
docker buildx imagetools inspect nginx:latest | grep Digest

# Verify a pulled image matches expected digest
EXPECTED="sha256:abc..."
ACTUAL=$(docker inspect nginx:latest --format '{{index .RepoDigests 0}}')
[[ "$ACTUAL" == *"$EXPECTED"* ]] && echo "OK" || echo "MISMATCH"
```

---

## Key Commands Reference

| Command | Purpose |
|---------|---------|
| `docker login REGISTRY` | Authenticate to registry |
| `docker logout REGISTRY` | Remove credentials |
| `docker push IMAGE` | Push to registry |
| `docker pull IMAGE` | Pull from registry |
| `docker tag SRC DST` | Create new tag (reference) |
| `docker buildx imagetools inspect` | Inspect remote image manifest |

---

## Lab Exercises

**Exercise 1**: Set up and use a local registry.
```bash
docker run -d --name local-registry --restart=always -p 5000:5000 registry:2

# Build something and push to local registry
cat > /tmp/test.Dockerfile << 'EOF'
FROM alpine
CMD ["echo", "from local registry"]
EOF

docker build -f /tmp/test.Dockerfile -t localhost:5000/test-image:v1.0 .
docker push localhost:5000/test-image:v1.0

# Verify it's there
curl http://localhost:5000/v2/_catalog
curl http://localhost:5000/v2/test-image/tags/list

# Pull and run it
docker pull localhost:5000/test-image:v1.0
docker run --rm localhost:5000/test-image:v1.0
docker rm -f local-registry
```

**Exercise 2**: Tag strategy with git commits.
```bash
GIT_SHA=$(git rev-parse --short HEAD 2>/dev/null || echo "abc1234")
docker build -t myapp:${GIT_SHA} -t myapp:latest .
docker images myapp
```

**Exercise 3**: Inspect a remote image manifest without pulling.
```bash
docker buildx imagetools inspect nginx:latest
# Shows: digest, platform support (linux/amd64, linux/arm64, etc.)
```

---

## Gotchas / Traps
- `docker push` without a registry prefix pushes to Docker Hub under your username. Add registry prefix explicitly for private registries.
- Docker Hub **rate limits** anonymous pulls. In CI, always `docker login` before any `docker pull`.
- Credentials in `~/.docker/config.json` are **base64-encoded, not encrypted** (unless you use a credential helper like `docker-credential-pass`). Don't put this file in version control.
- `docker tag` does not copy layers — it creates a new reference (alias) to the same image ID. Tags are lightweight.
- Deleting a tag from a registry doesn't delete the layers if other tags reference them. True image deletion requires the registry's GC to run.
- ECR automatically expires images based on lifecycle policies. Set these up or your registry will grow unboundedly.

## Next

→ [[10_DOCKER_COMPOSE]] — Multi-container apps with Compose
