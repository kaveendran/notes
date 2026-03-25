# 05 — Docker Swarm: Volumes & Storage

## The Storage Challenge in Swarm

Containers are ephemeral — when a task restarts or moves to another node, local data is lost. Swarm adds another challenge: **tasks can be scheduled on ANY node**, so you need storage that is accessible from all nodes.

```
Problem:
  Task on Node 1 writes to /data
  Task restarts → moves to Node 2
  /data on Node 2 is empty!

Solution: Shared/distributed storage
```

---

## Volume Types

### 1. Named Volume (local)
Default driver — data lives on the node running the container.

```bash
docker service create \
  --name web \
  --mount type=volume,source=web-data,target=/app/data \
  nginx
```

> Only safe for stateless services or single-replica stateful services with placement constraint.

### 2. Bind Mount
Mount a host directory into the container:

```bash
docker service create \
  --name web \
  --mount type=bind,source=/host/data,target=/container/data \
  nginx
```

> Binds to a specific node — combine with placement constraint.

### 3. tmpfs Mount (in-memory)
Temporary, in-memory storage:

```bash
docker service create \
  --mount type=tmpfs,target=/tmp \
  myapp
```

---

## Shared Storage Solutions

### Option A: NFS Volume
```bash
# Create NFS-backed volume on each node (or use volume plugin)
docker volume create \
  --driver local \
  --opt type=nfs \
  --opt o=addr=192.168.1.100,rw \
  --opt device=:/exports/data \
  nfs-data

docker service create \
  --name db \
  --mount type=volume,source=nfs-data,target=/var/lib/postgresql/data \
  postgres:15
```

### Option B: Volume Plugins
Popular distributed volume plugins:

| Plugin | Storage Backend |
|--------|----------------|
| `rexray/s3fs` | AWS S3 |
| `rexray/ebs` | AWS EBS |
| `rexray/gcepd` | Google Persistent Disk |
| `portworx` | Portworx distributed storage |
| `vieux/sshfs` | SSH/SFTP |

```bash
# Install plugin
docker plugin install rexray/ebs \
  EBS_ACCESSKEY=xxx EBS_SECRETKEY=yyy

# Create volume using plugin
docker volume create --driver rexray/ebs --name my-ebs-vol

# Use in service
docker service create \
  --mount type=volume,source=my-ebs-vol,target=/data,volume-driver=rexray/ebs \
  myapp
```

### Option C: GlusterFS / Ceph
Production-grade distributed filesystems mounted as NFS or native volumes across all nodes.

---

## Stateful Services: Best Practices

### Use placement constraint to pin to a node
```bash
docker service create \
  --name postgres \
  --replicas 1 \
  --constraint 'node.labels.role==db' \
  --mount type=volume,source=pg-data,target=/var/lib/postgresql/data \
  postgres:15
```

Add the label to the intended node:
```bash
docker node update --label-add role=db worker-1
```

### Never use replicas > 1 with local volumes for stateful apps
Each replica would have its own independent data. Use:
- Replicas=1 with persistent volume, OR
- Proper distributed DB (e.g., PostgreSQL with replication), OR
- Kubernetes with StatefulSets (for more complex needs)

---

## Volume Management

```bash
# List volumes
docker volume ls

# Inspect a volume
docker volume inspect web-data

# Remove unused volumes
docker volume prune

# Remove specific volume
docker volume rm web-data
```

---

## Service with Full Storage Config

```bash
docker service create \
  --name wordpress \
  --replicas 1 \
  --constraint 'node.labels.storage==true' \
  --mount type=volume,source=wp-content,target=/var/www/html/wp-content \
  --mount type=bind,source=/host/uploads,target=/var/www/html/uploads,readonly \
  --env WORDPRESS_DB_HOST=db:3306 \
  --network wp-network \
  wordpress:latest
```

---

## Next Steps
→ `06_SECRETS.md` — Managing secrets and configs securely
