# 16 — Resource Constraints

## Theory

### Why Constrain Resources?
Without limits:
- One rogue container can consume all RAM → OOM kills other containers
- One CPU-hungry container starves all others
- One container fills disk → host crashes

With limits: predictable, safe multi-tenant operation.

### Memory Limits

```bash
# Hard memory limit (container killed if exceeded)
docker run --memory=512m myapp        # 512 MiB
docker run --memory=1g myapp          # 1 GiB

# Soft limit (kernel may evict pages, but not killed)
docker run --memory-reservation=256m myapp

# Swap limit (memory + swap combined)
docker run --memory=512m --memory-swap=1g myapp   # 512m RAM + 512m swap
docker run --memory=512m --memory-swap=-1 myapp   # unlimited swap
docker run --memory=512m --memory-swap=512m myapp # no swap (swap = memory limit)
```

### The OOM Killer
When a container exceeds its memory limit, the Linux OOM (Out-of-Memory) Killer terminates the process. This shows as:
- Exit code 137 (128 + SIGKILL = 137)
- `docker inspect` shows `OOMKilled: true`

```bash
# Check if a container was OOM killed
docker inspect CONTAINER --format '{{.State.OOMKilled}}'
docker inspect CONTAINER --format '{{.State.ExitCode}}'  # 137 means OOM killed

# On host: dmesg shows OOM events
dmesg | grep -i "oom\|killed process"
```

### CPU Constraints

```bash
# Limit to specific number of CPUs (decimal OK)
docker run --cpus=1.5 myapp           # up to 1.5 CPU cores

# CPU shares (relative weight, not hard limit)
docker run --cpu-shares=512 myapp     # default is 1024
# If two containers compete and one has 512, other has 1024 → 1:2 ratio

# Pin to specific CPU cores
docker run --cpuset-cpus="0,1" myapp  # only cores 0 and 1
docker run --cpuset-cpus="0-3" myapp  # cores 0 through 3

# CPU period and quota (low-level)
docker run --cpu-period=100000 --cpu-quota=50000 myapp
# = 50% of one CPU (quota/period)
```

Difference:
- `--cpus` is a hard limit (uses CFS bandwidth control)
- `--cpu-shares` is a soft weight (only kicks in under contention)

### Disk I/O Constraints

```bash
# Limit read rate
docker run --device-read-bps /dev/sda:10mb myapp    # max 10MB/s read
docker run --device-write-bps /dev/sda:5mb myapp    # max 5MB/s write

# Limit IOPS
docker run --device-read-iops /dev/sda:1000 myapp   # max 1000 read ops/sec
docker run --device-write-iops /dev/sda:500 myapp
```

### Monitoring Resources

```bash
# Live stats for all containers
docker stats

# Stats without streaming (one snapshot)
docker stats --no-stream

# Specific containers
docker stats container1 container2 --no-stream

# Format stats
docker stats --format "table {{.Container}}\t{{.CPUPerc}}\t{{.MemUsage}}" --no-stream
```

### Updating Running Container Limits

```bash
# Change limits without restarting
docker update --memory=1g --cpus=2 CONTAINER
docker update --restart=always CONTAINER
```

### cgroups v1 vs v2

cgroups v2 (unified hierarchy) is default on modern Linux (kernel 5.2+, Ubuntu 22.04, Fedora 31+):

```bash
# Check which version your system uses
cat /sys/fs/cgroup/cgroup.controllers   # v2: file exists
ls /sys/fs/cgroup/memory/               # v1: directory exists

# v1 paths (per-container)
/sys/fs/cgroup/memory/docker/<container-id>/memory.limit_in_bytes
/sys/fs/cgroup/cpu/docker/<container-id>/cpu.cfs_quota_us

# v2 paths (unified)
/sys/fs/cgroup/system.slice/docker-<container-id>.scope/memory.max
/sys/fs/cgroup/system.slice/docker-<container-id>.scope/cpu.max
```

### Compose Resource Limits

```yaml
services:
  api:
    image: myapp
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 256M
```

Note: `deploy.resources` works with `docker compose` (v2 plugin). The old `mem_limit` and `cpus` at the service level are deprecated.

### Setting Sensible Defaults

Production rule of thumb:
```
Memory limit: 2x typical usage (room to spike, hard cap prevents cascade failure)
CPU limit: 1.5x typical usage (allow bursts)
Memory reservation: 0.7x typical (what we expect under normal load)
```

Always monitor actual usage before setting limits. Guessing too low = OOM kills in production.

---

## Key Commands Reference

| Command | Purpose |
|---------|---------|
| `docker run --memory=512m` | Hard memory limit |
| `docker run --cpus=1.5` | CPU limit |
| `docker run --cpuset-cpus="0,1"` | Pin to specific cores |
| `docker stats` | Live resource monitoring |
| `docker inspect ... OOMKilled` | Check if OOM killed |
| `docker update --memory=1g` | Change limits live |
| `docker run --device-read-bps` | I/O throttling |

---

## Lab Exercises

**Exercise 1**: Trigger OOM kill and observe.
```bash
# Run a container with 64MB limit
docker run -d --name oom-test --memory=64m python:3.12-slim python3 -c "
import time
data = []
print('Starting memory growth...')
while True:
    data.append('x' * 1024 * 1024)  # 1MB per iteration
    print(f'Allocated: {len(data)}MB')
    time.sleep(0.1)
"

# Watch it get killed
docker logs -f oom-test
sleep 10
docker inspect oom-test --format 'OOMKilled={{.State.OOMKilled}} ExitCode={{.State.ExitCode}}'
docker rm oom-test
```

**Exercise 2**: CPU limiting.
```bash
# Without limit — uses all available CPU
docker run -d --name cpu-hog alpine sh -c "while true; do :; done"
docker stats cpu-hog --no-stream

# With limit
docker update --cpus=0.5 cpu-hog
docker stats cpu-hog --no-stream   # CPU% stays near 50%
docker rm -f cpu-hog
```

**Exercise 3**: Monitor a real workload.
```bash
docker run -d --name monitored \
  --memory=256m \
  --cpus=0.5 \
  nginx

# Baseline stats
docker stats monitored --no-stream

# Check cgroup values on host
docker inspect monitored --format '{{.HostConfig.Memory}}'  # bytes
docker inspect monitored --format '{{.HostConfig.NanoCpus}}'  # nanocpus (cpus * 1e9)

docker rm -f monitored
```

---

## Gotchas / Traps
- **Memory limit without swap limit**: by default, `--memory` sets RAM limit but swap is unlimited. Container can swap massively, causing severe host performance issues. Always set `--memory-swap=<memory>` to disable swap, or set it explicitly.
- **OOM exit code 137**: you'll see random container deaths with exit code 137 in production. Always check `OOMKilled` before assuming application bug.
- **CPU shares vs cpus**: `--cpu-shares` is a soft weight. Under no contention, a container can use 100% CPU regardless of its shares. `--cpus` is a hard throttle. Use `--cpus` in production when you need guaranteed limits.
- **Compose `deploy.resources` requires Swarm OR v2 plugin**: in pure compose (non-Swarm), `deploy.resources` is honored by the Compose plugin (v2). The old `mem_limit:` syntax is ignored in newer Compose versions.
- `docker update` changes take effect immediately for memory on cgroups v1. On v2, there can be slight delay. Test in your environment.

## Next

→ [[17_LOGGING]] — Log drivers, structured logging, log rotation, aggregation
