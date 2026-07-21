# 22 — Internals and Debugging

## Theory

### The Full Stack

```
docker CLI
    │ HTTP REST API (unix:///var/run/docker.sock or tcp://...)
    ↓
dockerd (Docker Daemon)
    │ gRPC (containerd.sock)
    ↓
containerd (runtime manager)
    │ OCI bundle (config.json + rootfs)
    ↓
containerd-shim-runc-v2 (one per container, keeps container alive)
    │
    ↓
runc (OCI runtime)
    │ clone() syscall with CLONE_NEWPID | CLONE_NEWNET | CLONE_NEWMNT | CLONE_NEWUTS | CLONE_NEWIPC
    ↓
container process (your app)
```

### OCI Specifications

**OCI Image Spec**: defines image format
- `config.json`: env, entrypoint, cmd, labels, user, working dir
- `manifest.json`: list of layers (diff IDs)
- Each layer: tar archive of filesystem changes

**OCI Runtime Spec**: defines how to run a container
- Takes an OCI bundle: `config.json` + `rootfs/` directory
- Specifies: namespaces, capabilities, mounts, process, hooks

```bash
# See what runc does: create an OCI bundle manually
mkdir -p /tmp/mycontainer/rootfs
docker export $(docker create alpine) | tar -xC /tmp/mycontainer/rootfs
cd /tmp/mycontainer
runc spec   # generates a default config.json
# Edit config.json to customize
runc run mycontainer   # run it directly with runc, no Docker!
```

### containerd

containerd manages the container lifecycle. You can interact with it directly:

```bash
# Install containerd CLI
apt-get install -y containerd

# containerd CLI (ctr)
ctr containers ls
ctr images ls
ctr tasks ls

# Pull an image
ctr images pull docker.io/library/nginx:latest

# Run a container via containerd directly (no Docker)
ctr run docker.io/library/nginx:latest mynginx
```

Docker adds layers on top: image building, Compose, volumes with drivers, networks. containerd is the runtime itself.

### Deep Debugging Techniques

#### 1. Enter Container Namespaces from Host

```bash
# Get container PID on host
docker inspect CONTAINER --format '{{.State.Pid}}'

# Enter network namespace
nsenter -t <PID> -n ip addr
nsenter -t <PID> -n ss -tlnp
nsenter -t <PID> -n netstat -tlnp

# Enter PID namespace
nsenter -t <PID> -p ps aux

# Enter all namespaces (like being inside the container, from host)
nsenter -t <PID> --all sh

# Difference: nsenter from host has host tools (strace, tcpdump, etc.)
# Very useful when container has no tools installed
```

#### 2. Attach to Running Container's Filesystem

```bash
# Mount container filesystem on host
docker inspect CONTAINER --format '{{.GraphDriver.Data.MergedDir}}'
ls $(docker inspect CONTAINER --format '{{.GraphDriver.Data.MergedDir}}')

# This is the container's root filesystem as seen on the host
# You can edit files here — changes reflect in container
```

#### 3. Trace System Calls

```bash
# Trace syscalls of a container process (from host)
docker inspect CONTAINER --format '{{.State.Pid}}'
strace -p <PID> -f -e trace=network   # trace network syscalls
strace -p <PID> -f -e trace=open,read,write  # file operations

# perf for performance profiling
perf top -p <PID>
```

#### 4. Network Debugging with nsenter

```bash
# Capture traffic inside container's network namespace
docker inspect CONTAINER --format '{{.State.Pid}}'
nsenter -t <PID> -n tcpdump -i eth0 -w /tmp/capture.pcap

# Or use a debug sidecar container with host network namespace of target
docker run -it --net=container:TARGET_CONTAINER nicolaka/netshoot
# Now inside netshoot: full network tools, inside TARGET's network namespace
```

`nicolaka/netshoot` is the debugging Swiss Army knife: curl, dig, nmap, tcpdump, iperf, ss, ip, etc.

#### 5. Debugging Crashed Containers

```bash
# Container exited — view last logs
docker logs CONTAINER

# Check exit code
docker inspect CONTAINER --format '{{.State.ExitCode}}'

# Check OOM status
docker inspect CONTAINER --format '{{.State.OOMKilled}}'

# Check health history
docker inspect CONTAINER --format '{{json .State.Health}}' | python3 -m json.tool

# Restart with different command (override CMD for inspection)
docker run -it --entrypoint sh crashed-image   # open shell instead of app

# Run the image but override everything for debugging
docker run -it --rm \
  -e DEBUG=true \
  --entrypoint /bin/sh \
  --user root \
  myapp:latest
```

#### 6. Live Event Monitoring

```bash
# Real-time stream of Docker daemon events
docker events

# Filter events
docker events --filter event=die
docker events --filter event=oom
docker events --filter container=CONTAINER_NAME

# Time-bounded
docker events --since 1h
docker events --since "2024-01-01T00:00:00" --until "2024-01-01T01:00:00"
```

#### 7. Docker Daemon Debugging

```bash
# Check daemon health
docker info
docker system info | grep -E "Storage|Memory|CPU"

# Enable debug mode in daemon
# Add to /etc/docker/daemon.json: "debug": true
sudo systemctl restart docker
# Now docker daemon logs include verbose debug output

# Docker daemon logs (systemd)
journalctl -u docker.service -f
journalctl -u docker.service --since "1 hour ago"

# Check daemon socket
ls -la /var/run/docker.sock
```

#### 8. Container Process Debugging

```bash
# Files open by container process
lsof -p <container-PID>

# Connections from container
ss -tnp | grep <container-PID>

# Memory map
pmap <container-PID>

# Open file descriptors
ls -la /proc/<container-PID>/fd

# Environment variables of container process (from host)
cat /proc/<container-PID>/environ | tr '\0' '\n'
```

### Understanding docker inspect Output

Key fields:

```json
{
  "State": {
    "Status": "running",
    "Running": true,
    "Paused": false,
    "Restarting": false,
    "OOMKilled": false,
    "Pid": 12345,
    "ExitCode": 0,
    "Error": "",
    "StartedAt": "2024-01-01T00:00:00Z",
    "FinishedAt": "0001-01-01T00:00:00Z",
    "Health": { "Status": "healthy", "FailingStreak": 0, "Log": [] }
  },
  "HostConfig": {
    "Binds": [],
    "Memory": 536870912,
    "CpuQuota": 50000,
    "RestartPolicy": { "Name": "unless-stopped", "MaximumRetryCount": 0 },
    "SecurityOpt": ["no-new-privileges"],
    "CapDrop": ["ALL"]
  },
  "NetworkSettings": {
    "IPAddress": "172.17.0.2",
    "Networks": { "bridge": { "IPAddress": "172.17.0.2" } }
  },
  "GraphDriver": {
    "Data": {
      "MergedDir": "/var/lib/docker/overlay2/abc/merged",
      "UpperDir": "/var/lib/docker/overlay2/abc/diff",
      "LowerDir": "/var/lib/docker/overlay2/xyz/diff:..."
    }
  }
}
```

### Common Failure Patterns

| Symptom | Likely Cause | Diagnosis |
|---------|-------------|-----------|
| Exit code 137 | OOM killed | `OOMKilled: true` in inspect |
| Container exits immediately | PID 1 exits | Check `docker logs` for error output |
| Port not reachable | Not published or wrong port | `docker port CONTAINER` |
| Can't connect to other container | Different networks, or no DNS | `docker network inspect` |
| Permission denied in container | Running as wrong user, volume permission | `docker exec ... id`, `ls -la /path` |
| Image pull fails | Auth, rate limit, network | `docker login`, check `DOCKER_HOST` |
| Build cache not used | Context changed or FROM changed | Use `docker build --progress=plain` |

---

## Lab Exercises

**Exercise 1**: Use nsenter to debug without tools in container.
```bash
docker run -d --name minimal gcr.io/distroless/static-debian12 \
  sh -c "while true; do sleep 1; done" 2>/dev/null || \
docker run -d --name minimal alpine sleep 1000

PID=$(docker inspect minimal --format '{{.State.Pid}}')
echo "Container PID: $PID"

# Debug network from host — container has no tools
nsenter -t $PID -n ip addr      # see container's network interfaces
nsenter -t $PID -n ss -tlnp    # see container's connections

docker rm -f minimal
```

**Exercise 2**: Live event monitoring.
```bash
# Start event monitor in background
docker events --filter event=start --filter event=die &
EVENTS_PID=$!

# Trigger events
docker run --rm alpine echo "hello"   # creates start + die events
docker run --rm alpine sh -c "exit 1"

# Stop monitoring
kill $EVENTS_PID
```

**Exercise 3**: Debug a crashing container.
```bash
# Container that crashes immediately
docker run --rm alpine sh -c "exit 127"
echo "Exit: $?"   # 127 = command not found

# Container with OOM
docker run -d --name oom-debug --memory=32m alpine \
  sh -c "while true; do cat /dev/zero > /dev/null; done"
sleep 5
docker inspect oom-debug --format 'OOMKilled={{.State.OOMKilled}}, ExitCode={{.State.ExitCode}}'
docker rm oom-debug

# Debug by overriding entrypoint
docker run -it --rm --entrypoint sh python:3.12-slim
# Now inspect the image environment
```

**Exercise 4**: Inspect overlay2 layers.
```bash
docker run -d --name overlay-debug nginx

MergedDir=$(docker inspect overlay-debug --format '{{.GraphDriver.Data.MergedDir}}')
UpperDir=$(docker inspect overlay-debug --format '{{.GraphDriver.Data.UpperDir}}')

echo "Merged (full view):"
ls $MergedDir/

echo "Upper (writable layer, initially empty):"
ls $UpperDir/

echo "Make a change..."
docker exec overlay-debug sh -c "echo test > /tmp/test.txt"

echo "Upper now has the change:"
ls $UpperDir/tmp/   # test.txt appears here

docker rm -f overlay-debug
```

---

## Gotchas / Traps
- `nsenter` requires the container's PID on the **host** process table, which you get from `docker inspect --format '{{.State.Pid}}'`. The PID inside the container (from `ps` inside the container) is different (typically 1).
- Accessing `GraphDriver.Data.MergedDir` requires root on the host. It's the overlay-mounted view of the container filesystem.
- `docker events` is a streaming command — it blocks. Run in background or a separate terminal.
- When a container exits immediately, `docker logs` is your first tool. The process output is captured even if the container is gone.
- containerd's `ctr` tool uses a different namespace than Docker. `ctr images ls` won't show Docker-pulled images unless you specify `--namespace moby`.

## Curriculum Complete

You now have complete coverage of Docker from internals to production. Return to the [[LABS/00_LAB_INDEX|Labs]] to build everything end-to-end.
