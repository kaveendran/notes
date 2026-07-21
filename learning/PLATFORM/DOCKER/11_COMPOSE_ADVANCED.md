# 11 — Compose Advanced

## Theory

### Override Files

Compose merges multiple files. This lets you have base config + environment-specific overrides:

```bash
# Default: Docker loads compose.yaml automatically
docker compose up

# Explicitly specify files (merged in order)
docker compose -f compose.yaml -f compose.prod.yaml up
docker compose -f compose.yaml -f compose.override.yaml up

# compose.override.yaml is auto-loaded if it exists
```

**compose.yaml** (base — no host ports, no dev mounts):
```yaml
services:
  web:
    image: myapp:latest
    environment:
      NODE_ENV: production
  db:
    image: postgres:16-alpine
    volumes:
      - db-data:/var/lib/postgresql/data
volumes:
  db-data:
```

**compose.override.yaml** (dev additions — auto-loaded):
```yaml
services:
  web:
    build: .                          # build locally in dev
    ports:
      - "3000:3000"
    volumes:
      - ./src:/app/src                # live reload
    environment:
      NODE_ENV: development
      DEBUG: "true"
  db:
    ports:
      - "5432:5432"                   # expose for local DB tools
```

**compose.prod.yaml** (production):
```yaml
services:
  web:
    image: myregistry.io/myapp:${TAG}  # pre-built image, no build
    deploy:
      replicas: 3
      resources:
        limits:
          memory: 512M
    restart: always
```

Merge rules:
- Scalar values (strings, numbers): later file wins
- Lists (ports, volumes, env): **concatenated** (both are kept)
- Mappings (environment): **merged** (later wins on same key)

### Profiles
Profiles let you conditionally start services:

```yaml
services:
  web:
    image: myapp
    # no profile = always starts

  db:
    image: postgres:16-alpine
    # no profile = always starts

  adminer:
    image: adminer            # DB web UI
    profiles: [dev, tools]    # only starts when dev or tools profile is active
    ports:
      - "8080:8080"

  prometheus:
    image: prom/prometheus
    profiles: [monitoring]
    ports:
      - "9090:9090"
```

```bash
docker compose up                        # starts web + db only
docker compose --profile dev up          # starts web + db + adminer
docker compose --profile monitoring up   # starts web + db + prometheus
docker compose --profile dev --profile monitoring up  # all
```

### Secrets in Compose

Docker secrets (file-based):
```yaml
services:
  web:
    image: myapp
    secrets:
      - db_password
      - api_key

secrets:
  db_password:
    file: ./secrets/db_password.txt    # read from file
  api_key:
    environment: MY_API_KEY            # read from env var
```

Inside the container, secrets are mounted at `/run/secrets/<secret_name>`:
```bash
# Application reads it from file:
cat /run/secrets/db_password
```

This is better than `environment:` because:
- Not visible in `docker inspect`
- Not in image history
- Can be rotated without rebuilding

### Extends (Reusing Config)

```yaml
# base/compose.yaml
services:
  base-web:
    image: nginx
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost"]
      interval: 30s

# app/compose.yaml
services:
  web:
    extends:
      file: ../base/compose.yaml
      service: base-web
    ports:
      - "80:80"
```

### Scaling Services

```bash
docker compose up --scale web=3 db=1   # run 3 web containers, 1 db
# Note: can't use container_name with scaled services (names must be unique)
# Note: all 3 share the same volume/network config
```

### Custom Network Config

```yaml
networks:
  app-net:
    driver: bridge
    ipam:
      driver: default
      config:
        - subnet: 172.28.0.0/16
          gateway: 172.28.0.1
    driver_opts:
      com.docker.network.bridge.name: my-bridge
```

### Anchors and Aliases (YAML reuse)

```yaml
x-common: &common-config           # define anchor
  restart: unless-stopped
  networks:
    - app-net
  logging:
    driver: json-file
    options:
      max-size: "10m"

services:
  web:
    <<: *common-config             # merge anchor
    image: myapp:latest

  api:
    <<: *common-config
    image: myapi:latest
```

---

## Key Commands Reference

| Command | Purpose |
|---------|---------|
| `docker compose -f a.yaml -f b.yaml up` | Merge multiple files |
| `docker compose --profile dev up` | Activate profile |
| `docker compose config` | Show merged final config |
| `docker compose up --scale web=3` | Scale a service |
| `docker compose run --rm svc cmd` | One-off in new container |

---

## Lab Exercises

**Exercise 1**: Override files for dev/prod.
```bash
mkdir override-test && cd override-test

cat > compose.yaml << 'EOF'
services:
  web:
    image: nginx:alpine
    environment:
      ENVIRONMENT: production
EOF

cat > compose.override.yaml << 'EOF'
services:
  web:
    ports:
      - "8080:80"
    environment:
      ENVIRONMENT: development
      DEBUG: "true"
EOF

docker compose config   # see merged result
docker compose up -d
docker compose exec web env | grep -E "ENV|DEBUG"
docker compose down
cd ..
```

**Exercise 2**: Profiles for optional services.
```bash
cat > compose.yaml << 'EOF'
services:
  app:
    image: nginx:alpine
    ports:
      - "8080:80"

  debug-tools:
    image: nicolaka/netshoot
    profiles: [debug]
    network_mode: "service:app"
    command: tail -f /dev/null
EOF

docker compose up -d               # only app starts
docker compose --profile debug up -d  # both start
docker compose --profile debug exec debug-tools ip addr
docker compose --profile debug down
```

**Exercise 3**: File-based secrets.
```bash
mkdir -p secrets
echo "mysupersecretpassword" > secrets/db_pass.txt

cat > compose.yaml << 'EOF'
services:
  app:
    image: alpine
    command: sh -c "cat /run/secrets/db_pass && sleep 100"
    secrets:
      - db_pass

secrets:
  db_pass:
    file: ./secrets/db_pass.txt
EOF

docker compose up -d
docker compose exec app cat /run/secrets/db_pass
docker compose down
rm -rf secrets
```

---

## Gotchas / Traps
- `compose.override.yaml` is **automatically merged** — this trips people up. If you have a local override file and push the project, others get your local config. Check for this file in `.gitignore` if it contains local-only settings.
- Lists in Compose merge are **concatenated** — if base has `- 8080:80` and override also has `- 8080:80`, you end up with the port listed twice. Check with `docker compose config`.
- Profiles must be listed exactly — `--profile dev` won't activate a service with `profiles: [development]`.
- `docker secrets` (Swarm-native) and `compose secrets` (file-based) are different systems. Compose `secrets:` mounts files from the host; Swarm secrets are distributed by the manager.
- YAML anchors (`&` and `<<:`) are processed before Docker sees them — they're pure YAML. If you make errors in anchors, you get confusing YAML parse errors.

## Next

→ [[12_DEVELOPMENT_WORKFLOWS]] — Compose for dev, watch mode, live reload
