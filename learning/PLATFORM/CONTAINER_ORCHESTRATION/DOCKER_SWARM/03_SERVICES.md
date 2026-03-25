# 03 — Docker Swarm: Services & Replicas

## Service Lifecycle

```
CREATE → SCHEDULE → RUNNING → UPDATE/SCALE → REMOVE
```

---

## Creating Services

### Basic service
```bash
docker service create --name my-web nginx:latest
```

### With replicas and port mapping
```bash
docker service create \
  --name my-web \
  --replicas 3 \
  --publish published=80,target=80 \
  nginx:latest
```

### Full example with all common options
```bash
docker service create \
  --name api-service \
  --replicas 3 \
  --image myapp:v1.0 \
  --publish 8080:3000 \
  --env NODE_ENV=production \
  --env DB_HOST=db \
  --network app-network \
  --mount type=volume,source=app-data,target=/data \
  --constraint 'node.role==worker' \
  --reserve-cpu 0.5 \
  --reserve-memory 256mb \
  --limit-cpu 1.0 \
  --limit-memory 512mb \
  --restart-condition on-failure \
  --restart-max-attempts 3 \
  myregistry.com/api:v1.0
```

---

## Inspecting Services

```bash
# List all services
docker service ls

# Detailed service info
docker service inspect my-web
docker service inspect my-web --pretty

# List tasks (containers) for a service
docker service ps my-web

# Watch tasks in real time
watch docker service ps my-web

# Service logs
docker service logs my-web
docker service logs -f my-web          # follow
docker service logs --tail 50 my-web  # last 50 lines
```

---

## Scaling

```bash
# Scale a service
docker service scale my-web=5

# Scale multiple services at once
docker service scale web=3 api=5 worker=2
```

---

## Rolling Updates

```bash
# Update the image
docker service update --image nginx:1.25 my-web

# Control update behavior
docker service update \
  --image myapp:v2.0 \
  --update-parallelism 2 \
  --update-delay 10s \
  --update-failure-action rollback \
  my-web
```

### Update parameters explained:
| Parameter | Description | Example |
|-----------|-------------|---------|
| `--update-parallelism` | Tasks updated simultaneously | `2` |
| `--update-delay` | Wait time between batches | `30s`, `1m` |
| `--update-failure-action` | What to do on failure | `pause`, `continue`, `rollback` |
| `--update-monitor` | Monitor window per task | `30s` |
| `--update-max-failure-ratio` | Max failure ratio before stopping | `0.2` (20%) |

### Rollback
```bash
# Rollback to previous version
docker service rollback my-web

# Configure rollback behavior
docker service update \
  --rollback-parallelism 1 \
  --rollback-delay 5s \
  my-web
```

---

## Service Modes

### Replicated (default) — N copies spread across nodes
```bash
docker service create --mode replicated --replicas 3 nginx
```

### Global — One copy on EVERY node (e.g., logging agents, monitoring)
```bash
docker service create --mode global \
  --name node-exporter \
  prom/node-exporter
```

---

## Health Checks

```bash
docker service create \
  --name api \
  --health-cmd "curl -f http://localhost:3000/health || exit 1" \
  --health-interval 30s \
  --health-timeout 5s \
  --health-retries 3 \
  --health-start-period 60s \
  myapp:latest
```

---

## Resource Constraints

```bash
docker service create \
  --name worker \
  --reserve-cpu 0.25 \       # Guaranteed CPU
  --reserve-memory 128m \    # Guaranteed memory
  --limit-cpu 0.5 \          # Maximum CPU
  --limit-memory 256m \      # Maximum memory
  myworker:latest
```

---

## Placement Constraints

```bash
# Only on manager nodes
--constraint 'node.role==manager'

# Only on worker nodes
--constraint 'node.role==worker'

# By hostname
--constraint 'node.hostname==worker-1'

# By custom label
--constraint 'node.labels.env==production'
--constraint 'node.labels.region==us-east'

# Placement preferences (spread evenly)
--placement-pref 'spread=node.labels.region'
```

---

## Environment Variables & Secrets in Services

```bash
# Env vars (not secure)
docker service create --env KEY=value myapp

# Using secrets (secure)
echo "mysecretpassword" | docker secret create db_password -
docker service create \
  --secret db_password \
  --env DB_PASSWORD_FILE=/run/secrets/db_password \
  myapp
```

---

## Removing Services

```bash
docker service rm my-web
docker service rm service1 service2 service3
```

---

## Service Cheat Sheet

```bash
docker service create ...       # Create
docker service ls               # List
docker service ps <name>        # Show tasks
docker service inspect <name>   # Details
docker service logs <name>      # Logs
docker service scale <name>=N   # Scale
docker service update ...       # Update
docker service rollback <name>  # Rollback
docker service rm <name>        # Remove
```

---

## Next Steps
→ `04_NETWORKING.md` — Overlay networks and service discovery
