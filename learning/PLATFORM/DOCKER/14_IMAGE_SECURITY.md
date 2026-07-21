# 14 — Image Security

## Theory

### The Supply Chain Problem
Your container image is not just your code — it's your code + your base image + all the OS packages + all your language dependencies. Any CVE in any of those layers is a CVE in your running container.

```
Your container attack surface:
  ├── Your code (your responsibility)
  ├── Your dependencies (npm/pip/maven - you choose them)
  ├── Base image OS packages (you choose the base)
  └── Registry integrity (was the image tampered in transit?)
```

### Vulnerability Scanning with Trivy

Trivy is the industry standard — scans OS packages, language dependencies, misconfigurations:

```bash
# Install
curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh -s -- -b /usr/local/bin

# Scan a local image
trivy image myapp:latest

# Scan with severity filter
trivy image --severity HIGH,CRITICAL myapp:latest

# Scan a Dockerfile for misconfigs
trivy config ./Dockerfile

# Scan a directory (for source code scanning)
trivy fs ./myapp

# Exit with non-zero if CVEs found (CI integration)
trivy image --exit-code 1 --severity CRITICAL myapp:latest

# Output as JSON (for tooling)
trivy image --format json --output results.json myapp:latest

# Scan remote image (no pull)
trivy image nginx:latest

# Ignore specific CVEs (with justification file)
trivy image --ignorefile .trivyignore myapp:latest
```

`.trivyignore`:
```
# CVE-2023-1234 — not exploitable in our configuration (no network exposure)
CVE-2023-1234
```

### Choosing Minimal Base Images to Reduce CVEs

```bash
# See how many CVEs each base has
trivy image python:3.12          # hundreds of CVEs (full Debian)
trivy image python:3.12-slim     # fewer
trivy image python:3.12-alpine   # very few (musl, minimal packages)
trivy image gcr.io/distroless/python3  # fewest (no OS packages to CVE)
```

Rule: use the smallest base image that makes your app work.

### Image Signing with Cosign (Sigstore)

Cosign signs and verifies container images. Guarantees an image hasn't been tampered with since it was built.

```bash
# Install cosign
curl -fsSL https://github.com/sigstore/cosign/releases/latest/download/cosign-linux-amd64 \
  -o /usr/local/bin/cosign && chmod +x /usr/local/bin/cosign

# Generate key pair (for keyful signing)
cosign generate-key-pair
# Creates cosign.key (private) and cosign.pub (public)

# Sign an image
cosign sign --key cosign.key myregistry.io/myapp:v1.0

# Verify a signed image
cosign verify --key cosign.pub myregistry.io/myapp:v1.0

# Keyless signing (uses OIDC — GitHub Actions, Google, etc.)
# In GitHub Actions:
cosign sign myregistry.io/myapp:v1.0   # no key needed, uses OIDC token
```

Cosign stores signatures in the registry as a separate manifest alongside the image.

### SBOM — Software Bill of Materials

An SBOM is a machine-readable inventory of all components in your image.

```bash
# Generate SBOM with Syft
curl -sSfL https://raw.githubusercontent.com/anchore/syft/main/install.sh | sh -s -- -b /usr/local/bin

syft myapp:latest                          # print to stdout
syft myapp:latest -o spdx-json            # SPDX format
syft myapp:latest -o cyclonedx-json       # CycloneDX format
syft myapp:latest -o spdx-json > sbom.json

# Attach SBOM to image in registry (with cosign)
cosign attach sbom --sbom sbom.json myregistry.io/myapp:v1.0

# Scan SBOM for vulnerabilities (instead of scanning image)
grype sbom:./sbom.json
```

### Build Attestations (BuildKit)

Docker BuildKit can generate signed build provenance attestations — proof of when, where, and how an image was built:

```bash
# Build with SBOM + provenance attestations
docker buildx build \
  --sbom=true \
  --provenance=true \
  --push \
  -t myregistry.io/myapp:v1.0 .

# Inspect attestations
docker buildx imagetools inspect myregistry.io/myapp:v1.0 \
  --format '{{json .SBOM}}'
```

### Content Trust (DCT) — Legacy

Docker Content Trust (DCT) is the older signing mechanism using Notary:

```bash
export DOCKER_CONTENT_TRUST=1   # enables DCT globally
docker pull nginx:latest        # only pulls if signed
docker push myapp:v1.0          # automatically signs on push

# In production, prefer cosign over DCT
```

### Pinning Base Images

```dockerfile
# BAD: tag is mutable
FROM python:3.12-slim

# GOOD: pin by digest (immutable, verifiable)
FROM python:3.12-slim@sha256:a3ea269c...

# Get digest:
docker pull python:3.12-slim
docker inspect python:3.12-slim --format '{{index .RepoDigests 0}}'
```

---

## Security Pipeline (CI Integration)

```yaml
# GitHub Actions example
jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Build image
        run: docker build -t myapp:${{ github.sha }} .

      - name: Scan for CVEs
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: myapp:${{ github.sha }}
          severity: 'HIGH,CRITICAL'
          exit-code: '1'

      - name: Generate SBOM
        run: syft myapp:${{ github.sha }} -o spdx-json > sbom.json

      - name: Sign image
        run: cosign sign --key ${{ secrets.COSIGN_KEY }} myregistry.io/myapp:${{ github.sha }}
```

---

## Lab Exercises

**Exercise 1**: Scan an image and see the CVE difference between bases.
```bash
# Install trivy first
trivy image --severity HIGH,CRITICAL python:3.12 2>&1 | tail -20
trivy image --severity HIGH,CRITICAL python:3.12-slim 2>&1 | tail -20
trivy image --severity HIGH,CRITICAL python:3.12-alpine 2>&1 | tail -20
# Compare CRITICAL/HIGH counts
```

**Exercise 2**: Scan your own built image.
```bash
# Build a simple image
cat > /tmp/scan-test.Dockerfile << 'EOF'
FROM python:3.12-slim
COPY requirements.txt /tmp/
RUN pip install -r /tmp/requirements.txt
EOF

echo "requests==2.28.0" > /tmp/requirements.txt   # older, may have CVEs
docker build -f /tmp/scan-test.Dockerfile -t scan-test .
trivy image scan-test
# See if requests 2.28.0 has any CVEs listed
```

**Exercise 3**: Pin base image by digest.
```bash
docker pull python:3.12-slim
DIGEST=$(docker inspect python:3.12-slim --format '{{index .RepoDigests 0}}' | cut -d@ -f2)
echo "FROM python@$DIGEST"
# Use this in your Dockerfile instead of the tag
```

---

## Gotchas / Traps
- **Scanning frequency**: CVEs are discovered daily. A scan that passed last week may fail today. Scan in CI on every build, and also on a scheduled basis for already-deployed images.
- **False positives**: Trivy may report CVEs in packages that aren't actually installed in your image's execution path. Use `.trivyignore` with documented justification, not to suppress blindly.
- **Digest pinning breaks automatic updates**: pinning to a digest means you never automatically get security patches. Set up Dependabot or Renovate to update digests automatically.
- **SBOM gap**: SBOMs generated from Dockerfiles capture installed packages but not dynamically loaded code or runtime dependencies. They're useful, not complete.
- **cosign keyless** requires an OIDC provider (GitHub, Google, etc.). Works great in CI but not in local dev. Use keyful signing for local testing.

## Next

→ [[15_SECRETS_MANAGEMENT]] — Secrets at rest, in transit, patterns at scale
