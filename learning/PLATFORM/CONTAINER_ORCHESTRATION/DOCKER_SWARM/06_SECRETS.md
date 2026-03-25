# 06 — Docker Swarm: Secrets & Configs

## Why Not Use Environment Variables for Secrets?

```bash
# BAD — visible in:
# - docker inspect output
# - process list (ps aux)
# - docker service inspect
# - CI/CD logs
docker service create --env DB_PASSWORD=mysecret myapp
```

Docker Swarm Secrets solve this by:
- Encrypting secrets at rest (Raft store) and in transit (TLS)
- Only delivering secrets to tasks that explicitly need them
- Mounting secrets as files in `/run/secrets/` (tmpfs — never written to disk)

---

## Secrets

### Create a secret
```bash
# From stdin (recommended — doesn't appear in shell history)
echo "mysupersecretpassword" | docker secret create db_password -

# From a file
docker secret create ssl_cert ./cert.pem
docker secret create app_config ./config.json

# From a variable (less preferred)
printf "secretvalue" | docker secret create api_key -
```

### List and inspect secrets
```bash
docker secret ls

docker secret inspect db_password
# Note: you CANNOT retrieve the secret value after creation
```

### Use a secret in a service
```bash
docker service create \
  --name api \
  --secret db_password \
  --secret api_key \
  myapp:latest
```

Secrets are mounted at `/run/secrets/<secret-name>` inside the container:
```bash
# Inside container:
cat /run/secrets/db_password
# → mysupersecretpassword
```

### Reading secrets in your app
```python
# Python example
with open('/run/secrets/db_password', 'r') as f:
    password = f.read().strip()
```

```javascript
// Node.js example
const fs = require('fs');
const password = fs.readFileSync('/run/secrets/db_password', 'utf8').trim();
```

### Custom secret mount path
```bash
docker service create \
  --name api \
  --secret source=db_password,target=database_password,mode=0400 \
  myapp
# Mounted at: /run/secrets/database_password
```

### Remove a secret
```bash
docker secret rm db_password
# (service using it must be updated first)
```

---

## Configs

Configs are similar to secrets but for **non-sensitive** configuration data. Unlike secrets, config values CAN be viewed after creation.

```bash
# Create a config from file
docker config create nginx_config ./nginx.conf

# Create from stdin
echo "server { listen 80; ... }" | docker config create nginx_conf -

# Use in service
docker service create \
  --name web \
  --config source=nginx_config,target=/etc/nginx/nginx.conf \
  nginx

# List configs
docker config ls

# Inspect (shows content — not sensitive)
docker config inspect nginx_config --pretty

# Remove
docker config rm nginx_config
```

---

## Rotating Secrets (Zero Downtime)

You cannot update a secret in place. Instead:

```bash
# 1. Create new secret
echo "newpassword" | docker secret create db_password_v2 -

# 2. Update service to use new secret
docker service update \
  --secret-rm db_password \
  --secret-add source=db_password_v2,target=db_password \
  api-service

# 3. Remove old secret
docker secret rm db_password
```

---

## Secrets in Docker Compose / Stack Files

```yaml
version: "3.8"

services:
  db:
    image: postgres:15
    secrets:
      - db_password
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password

  api:
    image: myapi:latest
    secrets:
      - db_password
      - api_key

secrets:
  db_password:
    external: true          # Already created via docker secret create
  api_key:
    file: ./api_key.txt     # Created from file at deploy time
```

---

## Security Best Practices

1. **Never hardcode secrets** in images, Dockerfiles, or environment variables
2. **Use external secrets** (already created) in production stacks
3. **Rotate secrets regularly** — use versioned names (v1, v2)
4. **Limit secret access** — only grant to services that need it
5. **Use read-only mode** when possible: `mode=0400`
6. **Audit secret access** via Docker audit logs

---

## Next Steps
→ `07_STACKS.md` — Deploying multi-service applications with Stacks
