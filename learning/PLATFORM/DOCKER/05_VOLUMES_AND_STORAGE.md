# 05 — Volumes and Storage

## Theory

### Why Containers Are Ephemeral by Default
Container writable layer (upperdir) exists only as long as the container exists. `docker rm` destroys all data written inside the container.

For persistence, you must explicitly mount storage into the container.

### Three Storage Types

```
1. Named Volumes      — Docker manages location; persists beyond container lifetime
2. Bind Mounts        — You specify a host path; directly maps into container
3. tmpfs Mounts       — In-memory only; lost on container stop; never written to disk
```

### Named Volumes

```bash
# Create a volume explicitly
docker volume create mydata

# Or let Docker create it during run
docker run -v mydata:/app/data myapp

# List volumes
docker volume ls

# Inspect volume (shows mountpoint on host)
docker volume inspect mydata
# Mountpoint: /var/lib/docker/volumes/mydata/_data

# Remove volume
docker volume rm mydata

# Remove all unused volumes
docker volume prune
```

Named volume properties:
- Docker manages the path on the host (`/var/lib/docker/volumes/`)
- Survives container removal
- Can be shared between containers
- Works correctly with volume drivers (NFS, EBS, etc.)
- Data persists even when no container uses it

### Bind Mounts

```bash
# Mount host directory into container
docker run -v /host/path:/container/path myapp
docker run -v $(pwd)/src:/app/src myapp   # relative with pwd

# Read-only bind mount (container cannot write)
docker run -v /host/path:/container/path:ro myapp

# New syntax (more explicit)
docker run --mount type=bind,source=/host/path,target=/container/path myapp
```

Bind mount properties:
- You control the path; host path must exist
- Changes on host are immediately visible in container (great for dev)
- Changes in container are immediately visible on host
- Not portable — path is host-specific
- Permission issues: container user UID may not match host file ownership

### tmpfs Mounts

```bash
# In-memory mount
docker run --tmpfs /app/cache myapp
docker run --tmpfs /run:rw,noexec,nosuid,size=100m myapp

# New syntax
docker run --mount type=tmpfs,destination=/app/cache,tmpfs-size=100m myapp
```

Use cases: sensitive data (tokens in memory, not disk), high-speed scratch space.

### Volume Syntax Comparison

```bash
# Short syntax: -v [source:]target[:options]
-v myvolume:/app/data              # named volume
-v /host/path:/app/data            # bind mount (absolute path = bind)
-v /app/data                       # anonymous volume (no name, avoid)

# Long syntax: --mount (explicit, no ambiguity)
--mount type=volume,source=mydata,target=/app/data
--mount type=bind,source=/host/path,target=/app/data,readonly
--mount type=tmpfs,destination=/tmp,tmpfs-size=64m
```

Recommendation: use `--mount` in scripts for clarity; `-v` shorthand in interactive use.

### Sharing Volumes Between Containers

```bash
# Container A writes data
docker run -d --name writer -v shared-data:/data alpine \
  sh -c "while true; do date >> /data/log.txt; sleep 1; done"

# Container B reads it
docker run -it --rm -v shared-data:/data alpine tail -f /data/log.txt

docker rm -f writer
docker volume rm shared-data
```

### Volume Drivers (Plugins)
Volumes can be backed by external storage via plugins:

```bash
# NFS volume
docker volume create --driver local \
  --opt type=nfs \
  --opt o=addr=192.168.1.100,rw \
  --opt device=:/exports/data \
  nfs-data

# AWS EBS (via rexray/ebs plugin)
docker volume create --driver rexray/ebs --opt size=20 prod-db-data
```

### Permissions and Ownership
The biggest bind mount gotcha. Files on the host have Unix ownership; containers have their own uid/gid space.

```bash
# Bad: host file owned by root, container runs as uid 1000 → permission denied
docker run -v /var/data:/app/data --user 1000 myapp

# Fix option 1: match UIDs
useradd -u 1000 appuser
chown -R 1000:1000 /var/data

# Fix option 2: use initContainer pattern to chown on startup (Compose)
# Fix option 3: use named volumes + set ownership in Dockerfile
```

---

## Key Commands Reference

| Command | Purpose |
|---------|---------|
| `docker volume create` | Create named volume |
| `docker volume ls` | List volumes |
| `docker volume inspect` | Show volume details + host path |
| `docker volume rm` | Remove volume (fails if in use) |
| `docker volume prune` | Remove all unused volumes |
| `docker run -v name:/path` | Mount named volume |
| `docker run -v /host:/container` | Bind mount |
| `docker run --tmpfs /path` | tmpfs (in-memory) mount |

---

## Lab Exercises

**Exercise 1**: Named volume persistence survives container removal.
```bash
docker volume create persist-test
docker run --rm -v persist-test:/data alpine sh -c "echo 'hello from first container' > /data/msg.txt"
docker run --rm -v persist-test:/data alpine cat /data/msg.txt
# Data survived despite container being removed
docker volume rm persist-test
```

**Exercise 2**: Bind mount for live development.
```bash
mkdir -p /tmp/webroot
echo "<h1>Version 1</h1>" > /tmp/webroot/index.html
docker run -d --name dev-web -p 8080:80 -v /tmp/webroot:/usr/share/nginx/html nginx
curl http://localhost:8080

# Update file on host
echo "<h1>Version 2 - live!</h1>" > /tmp/webroot/index.html
curl http://localhost:8080   # immediately reflects change

docker rm -f dev-web
```

**Exercise 3**: Observe the difference between named and anonymous volumes.
```bash
# Anonymous volume — hard to reference later
docker run -d --name anon -v /data alpine sleep 1000
docker volume ls   # see a volume with a random hash name
docker rm anon
docker volume prune  # orphaned volume stays until pruned

# Named — easy to reference
docker run -d --name named -v my-named:/data alpine sleep 1000
docker volume ls   # see "my-named"
docker rm named
docker volume inspect my-named  # still exists
docker volume rm my-named
```

**Exercise 4**: tmpfs — writes stay in RAM.
```bash
docker run --rm --tmpfs /cache:size=64m alpine sh -c "
  dd if=/dev/zero of=/cache/bigfile bs=1M count=32
  ls -lh /cache/
  echo 'Data written to RAM only — not on disk'
"
```

---

## Gotchas / Traps
- An **anonymous volume** (no name, just `-v /path`) is created per-container. When the container is removed, the data is hard to recover. Always use named volumes for data you care about.
- `docker run -v /app/node_modules` in Compose is a common pattern — it creates an anonymous volume that "shadows" the host's node_modules. This prevents host node_modules from overriding container node_modules. But it means changes to node_modules on host don't reflect in container.
- **Bind mounts on Mac/Windows**: Docker Desktop uses a VM, so bind mounts go through a filesystem sync layer. This causes significant performance overhead on large directories (like `node_modules`). Use named volumes for performance-sensitive data.
- `docker volume rm` fails if any container (even stopped) is using the volume. You must remove the container first.
- Volume data is NOT included in `docker commit` — committing a container only captures the writable layer, not volume contents.

## Next

→ [[06_NETWORKING]] — Docker networking: bridge, host, overlay, DNS
