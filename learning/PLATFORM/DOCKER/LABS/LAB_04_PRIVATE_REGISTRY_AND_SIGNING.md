# Lab 04 — Private Registry + Image Signing

Parent: [[00_LAB_INDEX]]
Prev: [[LAB_03_FULL_STACK_COMPOSE]]
Next: [[LAB_05_SECURITY_HARDENING]]

---

## What You'll Build

A local private registry with:
- TLS-enabled private registry (self-signed cert)
- Image push/pull workflow
- Cosign image signing + verification
- Admission policy: only signed images pass verification

---

## Part A: Private Registry with TLS

```bash
mkdir -p docker-lab-04/{certs,auth,registry-data} && cd docker-lab-04
```

### Generate Self-Signed Certificate

```bash
# Generate CA + server certificate for registry.local
openssl genrsa -out certs/ca.key 4096
openssl req -new -x509 -days 365 -key certs/ca.key -out certs/ca.crt \
  -subj "/CN=Local Registry CA"

openssl genrsa -out certs/registry.key 2048
openssl req -new -key certs/registry.key -out certs/registry.csr \
  -subj "/CN=registry.local"

# SAN extension for localhost and custom hostname
cat > certs/san.ext << 'EOF'
subjectAltName = DNS:registry.local, DNS:localhost, IP:127.0.0.1
EOF

openssl x509 -req -days 365 \
  -in certs/registry.csr \
  -CA certs/ca.crt -CAkey certs/ca.key -CAcreateserial \
  -out certs/registry.crt \
  -extfile certs/san.ext
```

### Create Registry Auth (htpasswd)

```bash
# Create basic auth credentials
docker run --rm httpd:2.4 htpasswd -Bbn admin secretpassword > auth/htpasswd
cat auth/htpasswd
```

### Registry Compose

`compose.yaml`:
```yaml
services:
  registry:
    image: registry:2
    ports:
      - "5000:443"
    environment:
      REGISTRY_HTTP_ADDR: 0.0.0.0:443
      REGISTRY_HTTP_TLS_CERTIFICATE: /certs/registry.crt
      REGISTRY_HTTP_TLS_KEY: /certs/registry.key
      REGISTRY_AUTH: htpasswd
      REGISTRY_AUTH_HTPASSWD_REALM: Registry Realm
      REGISTRY_AUTH_HTPASSWD_PATH: /auth/htpasswd
      REGISTRY_STORAGE_DELETE_ENABLED: "true"
    volumes:
      - ./certs:/certs:ro
      - ./auth:/auth:ro
      - ./registry-data:/var/lib/registry
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "sh", "-c", "wget -qO- --no-check-certificate https://localhost:443/v2/ || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 3
```

### Trust the CA and Start

```bash
# Trust self-signed CA (Linux)
sudo cp certs/ca.crt /usr/local/share/ca-certificates/local-registry-ca.crt
sudo update-ca-certificates

# On macOS:
# sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain certs/ca.crt

# For Docker daemon to trust it (alternative to system trust):
sudo mkdir -p /etc/docker/certs.d/localhost:5000
sudo cp certs/ca.crt /etc/docker/certs.d/localhost:5000/ca.crt

docker compose up -d
sleep 3
docker compose ps

# Test registry API
curl --cacert certs/ca.crt -u admin:secretpassword https://localhost:5000/v2/
# Should return: {}
```

### Push and Pull

```bash
# Login to private registry
docker login localhost:5000 --username admin --password secretpassword

# Build an image to push
docker build -t localhost:5000/myapp:v1.0 -f- . << 'EOF'
FROM alpine:3.19
LABEL org.opencontainers.image.title="Lab 04 App"
CMD ["sh", "-c", "echo Hello from private registry v$VERSION"]
EOF

# Push
docker push localhost:5000/myapp:v1.0

# List images in registry
curl --cacert certs/ca.crt -u admin:secretpassword \
  https://localhost:5000/v2/_catalog
# {"repositories":["myapp"]}

curl --cacert certs/ca.crt -u admin:secretpassword \
  https://localhost:5000/v2/myapp/tags/list
# {"name":"myapp","tags":["v1.0"]}

# Delete local image and pull from registry
docker rmi localhost:5000/myapp:v1.0
docker pull localhost:5000/myapp:v1.0
docker run --rm localhost:5000/myapp:v1.0
```

---

## Part B: Image Signing with Cosign

### Install Cosign

```bash
curl -fsSL https://github.com/sigstore/cosign/releases/latest/download/cosign-linux-amd64 \
  -o /usr/local/bin/cosign && chmod +x /usr/local/bin/cosign
cosign version
```

### Generate Signing Key Pair

```bash
cosign generate-key-pair
# Creates: cosign.key (private) and cosign.pub (public)
# Stores private key encrypted with a passphrase you enter
```

### Sign an Image

```bash
# Push image first (signing works on registry images)
docker push localhost:5000/myapp:v1.0

# Sign (cosign stores signature in registry alongside image)
COSIGN_PASSWORD=your-passphrase \
cosign sign \
  --key cosign.key \
  --allow-insecure-registry \
  localhost:5000/myapp:v1.0

# See what cosign pushed (signature manifest)
curl --cacert certs/ca.crt -u admin:secretpassword \
  https://localhost:5000/v2/_catalog
# Now includes sha256-<digest>.sig entries
```

### Verify a Signed Image

```bash
# Verify (should succeed)
COSIGN_PASSWORD=your-passphrase \
cosign verify \
  --key cosign.pub \
  --allow-insecure-registry \
  localhost:5000/myapp:v1.0 \
  | python3 -m json.tool

# Try to verify an unsigned image (should fail)
docker build -t localhost:5000/unsigned:v1.0 - << 'EOF'
FROM alpine
CMD echo "I am unsigned"
EOF
docker push localhost:5000/unsigned:v1.0

cosign verify \
  --key cosign.pub \
  --allow-insecure-registry \
  localhost:5000/unsigned:v1.0
# Error: no signatures found
```

### Sign with Attestations

```bash
# Create a simple vulnerability report
cat > scan-results.json << 'EOF'
{
  "scanner": "trivy",
  "scanned_at": "2024-01-01T00:00:00Z",
  "critical_cves": 0,
  "high_cves": 0
}
EOF

# Attach attestation to image
cosign attest \
  --key cosign.key \
  --predicate scan-results.json \
  --type custom \
  --allow-insecure-registry \
  localhost:5000/myapp:v1.0

# Verify attestation
cosign verify-attestation \
  --key cosign.pub \
  --type custom \
  --allow-insecure-registry \
  localhost:5000/myapp:v1.0
```

---

## Part C: Build a Signing Pipeline

```bash
# signing-pipeline.sh
#!/bin/bash
set -euo pipefail

IMAGE="localhost:5000/myapp"
TAG="${1:-latest}"
FULL_IMAGE="${IMAGE}:${TAG}"

echo "==> Building image..."
docker build -t "$FULL_IMAGE" .

echo "==> Pushing to registry..."
docker push "$FULL_IMAGE"

echo "==> Scanning for CVEs..."
trivy image --severity CRITICAL --exit-code 1 "$FULL_IMAGE" || {
  echo "FAIL: Critical CVEs found"
  exit 1
}

echo "==> Signing image..."
cosign sign --key cosign.key --allow-insecure-registry "$FULL_IMAGE"

echo "==> Verifying signature..."
cosign verify --key cosign.pub --allow-insecure-registry "$FULL_IMAGE"

echo "==> SUCCESS: $FULL_IMAGE is scanned, signed, and verified"
```

```bash
chmod +x signing-pipeline.sh
./signing-pipeline.sh v2.0
```

---

## Verification Checklist

- [ ] Registry accessible: `curl https://localhost:5000/v2/`
- [ ] Login works: `docker login localhost:5000`
- [ ] Push and pull succeed
- [ ] `cosign verify` succeeds for signed image
- [ ] `cosign verify` fails for unsigned image with "no signatures found"
- [ ] Registry catalog lists your pushed images
- [ ] Signature manifest appears in registry catalog (`sha256-xxx.sig`)

→ [[LAB_05_SECURITY_HARDENING]]
