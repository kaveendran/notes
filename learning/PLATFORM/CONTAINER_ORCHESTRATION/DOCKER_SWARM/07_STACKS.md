# 07 — Docker Swarm: Stacks & Compose

## What is a Stack?

A **Stack** is a group of services that make up an application, defined in a single `docker-compose.yml` file and deployed to a Swarm as a unit.

```
Stack: my-app
  ├── service: web    (nginx, 3 replicas)
  ├── service: api    (node, 5 replicas)
  ├── service: db     (postgres, 1 replica)
  └── service: cache  (redis, 1 replica)
```

---

## Stack vs Compose

| Feature | docker-compose | docker stack |
|---------|---------------|-------------|
| Multi-host | No | Yes |
| Runtime | Local | Swarm |
| Secrets | Limited | Full support |
| Configs | No | Yes |
| Scale | Manual | Built-in |
| Build images | Yes | No (use pre-built) |

> `docker stack` ignores `build:` directives — always push images to a registry first.

---

## Stack File Structure

```yaml
version: "3.8"

services:
  servicename:
    image: ...
    deploy:           # Swarm-specific config
      replicas: 3
      update_config:
        ...
      restart_policy:
        ...
    networks:
      - mynet
    secrets:
      - mysecret
    volumes:
      - myvolume:/data

networks:
  mynet:
    driver: overlay

volumes:
  myvolume:

secrets:
  mysecret:
    external: true
```

---

## Complete Stack Example

```yaml
# docker-compose.yml
version: "3.8"

services:
  nginx:
    image: nginx:1.25-alpine
    ports:
      - "80:80"
      - "443:443"
    configs:
      - source: nginx_conf
        target: /etc/nginx/nginx.conf
    networks:
      - frontend
    deploy:
      replicas: 2
      update_config:
        parallelism: 1
        delay: 10s
        failure_action: rollback
      restart_policy:
        condition: on-failure
        delay: 5s
        max_attempts: 3
      resources:
        limits:
          cpus: "0.5"
          memory: 128M
        reservations:
          cpus: "0.1"
          memory: 64M

  api:
    image: myapi:v2.0
    networks:
      - frontend
      - backend
    secrets:
      - db_password
      - jwt_secret
    environment:
      NODE_ENV: production
      DB_HOST: postgres
      DB_PASSWORD_FILE: /run/secrets/db_password
    deploy:
      replicas: 3
      update_config:
        parallelism: 1
        delay: 30s
        failure_action: rollback
        monitor: 60s
        max_failure_ratio: 0.3
      placement:
        constraints:
          - node.role == worker
      restart_policy:
        condition: any
        delay: 10s
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

  postgres:
    image: postgres:15-alpine
    networks:
      - backend
    secrets:
      - db_password
    environment:
      POSTGRES_DB: mydb
      POSTGRES_USER: myuser
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    volumes:
      - pg_data:/var/lib/postgresql/data
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.labels.role == database
      restart_policy:
        condition: on-failure

  redis:
    image: redis:7-alpine
    networks:
      - backend
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure

networks:
  frontend:
    driver: overlay
  backend:
    driver: overlay
    driver_opts:
      encrypted: "true"

volumes:
  pg_data:

secrets:
  db_password:
    external: true
  jwt_secret:
    external: true

configs:
  nginx_conf:
    file: ./nginx/nginx.conf
```

---

## Stack Commands

```bash
# Deploy a stack
docker stack deploy -c docker-compose.yml myapp

# List stacks
docker stack ls

# List services in a stack
docker stack services myapp

# List tasks in a stack
docker stack ps myapp

# Remove a stack (removes all services, networks)
docker stack rm myapp
```

---

## Update a Stack

Just edit the compose file and redeploy:
```bash
# Edit docker-compose.yml...
docker stack deploy -c docker-compose.yml myapp
# Swarm will only update changed services
```

---

## Environment-Specific Configs

Use multiple compose files for different environments:

```bash
# Base file
docker-compose.yml

# Override for production
docker-compose.prod.yml

# Deploy with both
docker stack deploy \
  -c docker-compose.yml \
  -c docker-compose.prod.yml \
  myapp
```

---

## Deploy Script Pattern

```bash
#!/bin/bash
# deploy.sh

set -e

STACK_NAME="myapp"
VERSION=$1

if [ -z "$VERSION" ]; then
  echo "Usage: ./deploy.sh <version>"
  exit 1
fi

# Create secrets if they don't exist
docker secret ls | grep db_password || \
  echo "$DB_PASSWORD" | docker secret create db_password -

# Set image version in environment
export APP_VERSION=$VERSION

# Deploy
docker stack deploy \
  -c docker-compose.yml \
  --with-registry-auth \
  $STACK_NAME

echo "Deployment complete: $STACK_NAME:$VERSION"
```

---

## Next Steps
→ `08_MONITORING.md` — Monitoring and logging Swarm services
