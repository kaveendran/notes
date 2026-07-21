# 15 — Secrets Management

## Theory

### Why Not Environment Variables?

Environment variables are the most common way to pass secrets. They're convenient but problematic:

```bash
docker run -e DB_PASSWORD=supersecret myapp
```

Problems:
1. Visible in `docker inspect` (anyone with Docker access can read it)
2. Visible in `docker history` if set during build
3. Passed to all child processes
4. Logged by many frameworks in debug mode
5. Visible in `/proc/<PID>/environ` on the host

### The Secret Hierarchy (Least to Most Secure)

```
ENV in Dockerfile      ← worst: baked into image, visible forever
docker run -e          ← bad: visible in inspect, process env
.env file (unencrypted)← bad: likely committed to git accidentally
Compose secrets (file) ← better: mounted as file, not in env
Docker Swarm secrets   ← good: encrypted at rest + in transit
External vault (Vault, AWS SM, GCP SM) ← best: ephemeral, audited
```

### Compose File-Based Secrets (Module 11 recap + more)

Secrets are mounted at `/run/secrets/<name>` in the container:

```yaml
services:
  app:
    image: myapp
    secrets:
      - db_password
      - api_key
    environment:
      # Reference the file path, not the value
      DB_PASSWORD_FILE: /run/secrets/db_password

secrets:
  db_password:
    file: ./secrets/db_password.txt
  api_key:
    environment: EXTERNAL_API_KEY   # from shell env, not file
```

Application reads the secret from file:
```python
# Python: read secret from file
def read_secret(name: str) -> str:
    try:
        with open(f"/run/secrets/{name}") as f:
            return f.read().strip()
    except FileNotFoundError:
        return os.environ.get(name, "")

db_password = read_secret("db_password")
```

```javascript
// Node.js: read secret from file
const fs = require('fs');
const dbPassword = fs.readFileSync('/run/secrets/db_password', 'utf8').trim();
```

### Docker Swarm Secrets (Encrypted)

Swarm secrets are:
- Encrypted at rest (AES-256-GCM) in the Swarm manager's Raft log
- Encrypted in transit to workers (TLS)
- Mounted as tmpfs (in-memory, not on disk) inside the container
- Accessible only to services that are explicitly granted access

```bash
# Create a secret
echo "mysupersecretpassword" | docker secret create db_password -
docker secret ls
docker secret inspect db_password   # shows metadata, NOT the value

# Grant to a service
docker service create \
  --name myapp \
  --secret db_password \
  myapp:latest

# In the container: /run/secrets/db_password
```

Swarm secrets require Docker Swarm mode (`docker swarm init`).

### AWS Secrets Manager Integration Pattern

```python
# app/secrets.py — fetch at startup, cache in memory
import boto3
import json

def get_secret(secret_name: str, region: str = "us-east-1") -> dict:
    client = boto3.client("secretsmanager", region_name=region)
    response = client.get_secret_value(SecretId=secret_name)
    return json.loads(response["SecretString"])

# At app startup:
secrets = get_secret("prod/myapp/db")
DB_PASSWORD = secrets["password"]
```

The container needs IAM role (via EC2 instance role or ECS task role) — no credentials embedded.

### HashiCorp Vault Integration Pattern

```python
import hvac

client = hvac.Client(url="https://vault.company.com")
# Authenticate via AppRole or Kubernetes auth
client.auth.approle.login(role_id=ROLE_ID, secret_id=SECRET_ID)

# Read secret
secret = client.secrets.kv.read_secret_version(path="myapp/db")
DB_PASSWORD = secret["data"]["data"]["password"]
```

### Vault Agent Sidecar Pattern

Vault Agent runs as a sidecar container, writes secrets to a shared volume:

```yaml
services:
  vault-agent:
    image: hashicorp/vault:1.16
    command: ["agent", "-config=/etc/vault/agent.hcl"]
    volumes:
      - secrets-vol:/secrets
      - ./vault-agent.hcl:/etc/vault/agent.hcl

  app:
    image: myapp
    volumes:
      - secrets-vol:/run/secrets   # read secrets written by agent
    depends_on:
      - vault-agent

volumes:
  secrets-vol:
    driver: local
    driver_opts:
      type: tmpfs    # in-memory — secrets never hit disk
      device: tmpfs
```

### BuildKit Secret Mounts (Build-Time Secrets)

For secrets needed during build (e.g., private npm registry token) that should NOT be in the final image:

```dockerfile
# syntax=docker/dockerfile:1
FROM node:20-slim AS builder
WORKDIR /app

# Secret is mounted only during this RUN — not in image
RUN --mount=type=secret,id=npm_token \
    NPM_TOKEN=$(cat /run/secrets/npm_token) \
    npm config set //registry.npmjs.org/:_authToken $NPM_TOKEN \
    && npm ci

COPY . .
RUN npm run build
```

```bash
# Pass secret at build time (never in image layers)
docker buildx build \
  --secret id=npm_token,src=~/.npmtoken \
  -t myapp:latest .
```

### Anti-Patterns to Avoid

```dockerfile
# BAD: secret in ENV — visible in docker inspect and image history
ENV DB_PASSWORD=supersecret

# BAD: secret in ARG — in image history (docker history --no-trunc)
ARG DB_PASSWORD
RUN curl -u admin:$DB_PASSWORD https://internal-api/init

# BAD: secret baked into COPY'd config file
COPY config.yaml .   # config.yaml contains hardcoded secrets
```

---

## Key Patterns Reference

| Pattern | Visibility | Encrypted at Rest | Production Ready |
|---------|-----------|------------------|-----------------|
| ENV in Dockerfile | Everywhere | No | Never |
| `docker run -e` | docker inspect | No | No |
| Compose secrets (file) | /run/secrets only | No | Dev/Staging |
| Swarm secrets | /run/secrets only | Yes (Raft) | Yes (small-scale) |
| AWS/GCP/Azure secrets | Fetched at startup | Yes | Yes |
| Vault | Fetched at startup | Yes, dynamic | Yes (enterprise) |
| BuildKit secret mount | Not in image | N/A | Yes (CI) |

---

## Lab Exercises

**Exercise 1**: Compare ENV vs file-based secret visibility.
```bash
# ENV — visible in inspect
docker run -d --name env-test -e MY_SECRET=exposed alpine sleep 1000
docker inspect env-test | grep MY_SECRET   # visible!
docker rm -f env-test

# File-based secret
mkdir -p /tmp/secrets
echo "hidden_secret" > /tmp/secrets/my_secret

cat > /tmp/secret-test.compose.yaml << 'EOF'
services:
  app:
    image: alpine
    command: sleep 1000
    secrets:
      - my_secret

secrets:
  my_secret:
    file: /tmp/secrets/my_secret
EOF

docker compose -f /tmp/secret-test.compose.yaml up -d
docker inspect $(docker compose -f /tmp/secret-test.compose.yaml ps -q app) | grep -i secret
# Secret VALUE is not visible in inspect (only mount metadata)
docker compose -f /tmp/secret-test.compose.yaml exec app cat /run/secrets/my_secret
docker compose -f /tmp/secret-test.compose.yaml down
```

**Exercise 2**: BuildKit secret at build time.
```bash
mkdir /tmp/secret-build && cd /tmp/secret-build

echo "my-private-token" > .token

cat > Dockerfile << 'EOF'
# syntax=docker/dockerfile:1
FROM alpine
RUN --mount=type=secret,id=token \
    TOKEN=$(cat /run/secrets/token) && \
    echo "Token length: ${#TOKEN}" && \
    echo "Build used secret but it's not in the image"
CMD ["echo", "no secret here"]
EOF

DOCKER_BUILDKIT=1 docker build --secret id=token,src=.token -t secret-test .
docker history secret-test   # token does NOT appear in history
docker run --rm secret-test  # "no secret here"
cd - && rm -rf /tmp/secret-build
```

---

## Gotchas / Traps
- `docker inspect` shows environment variables in plaintext. Anyone with Docker socket access (typically root-equivalent) can read secrets passed via `-e`. Treat Docker socket access as root.
- Compose `secrets:` from files are bind-mounted into the container. If the host file is readable, so is the secret. Restrict file permissions: `chmod 600 secrets/db_password.txt`.
- Secrets written to shared volumes must be in tmpfs or they'll persist on disk. Use `driver: local` with `type: tmpfs` for the secrets volume.
- **Never `COPY .env .`** in a Dockerfile. Your .env file ends up in the image, registry, and everywhere the image goes.
- BuildKit secret mounts (`--mount=type=secret`) only work with BuildKit enabled (`DOCKER_BUILDKIT=1` or `docker buildx build`).
- Rotating secrets in Compose requires restarting the container (since the file is read at runtime, app needs restart to pick up new value). Vault agent sidecar can handle rotation without container restart.

## Next

→ [[16_RESOURCE_CONSTRAINTS]] — CPU, memory, cgroups, OOM killer
