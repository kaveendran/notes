# 01 — What Is Docker (Internals That Matter)

Parent: [[00_CURRICULUM]] | Context: [[00_PLATFORM_OVERVIEW]]

## Theory

### The Wrong Mental Model
Most people learn Docker as "VMs but faster." That's wrong and will cause confusion later. Docker containers are **not VMs**. They are **isolated processes** running directly on the host kernel.

```
VM:                                Container:
+------------------+               +------------------+
| App              |               | App              |
| Guest OS (full)  |               | (no guest OS)    |
| Hypervisor       |               | Docker Engine    |
| Host OS          |               | Host OS + Kernel |
| Hardware         |               | Hardware         |
+------------------+               +------------------+
  ~500MB overhead                    ~MB overhead
  separate kernel                    shared host kernel
```

### The Real Answer: Linux Primitives

Docker is a **packaging and runtime layer** built on top of two Linux kernel features:

#### 1. Namespaces (isolation)
Namespaces make a process *think* it's alone on a machine. Each container gets its own:

| Namespace | Isolates |
|-----------|---------|
| `pid` | Process IDs — container sees PID 1, host has different PID |
| `net` | Network stack — own interfaces, routing table, ports |
| `mnt` | Filesystem mount points |
| `uts` | Hostname and domain name |
| `ipc` | Inter-process communication (shared memory, semaphores) |
| `user` | User and group IDs (user namespace) |
| `cgroup` | cgroup root (nested resource control) |

#### 2. cgroups (resource control)
Control Groups limit what a process *can use*:
- CPU shares and quotas
- Memory hard limits
- Block I/O throttling
- Network bandwidth (with tc)

```
Without cgroups: one container can consume all RAM → kills other containers
With cgroups:    each container has hard limits enforced by the kernel
```

#### 3. Union Filesystem (image layering)
Images are stacked read-only layers. The container gets a thin writable layer on top.

```
[Writable Layer]     ← container-specific, ephemeral
[App Layer]          ← your code: COPY . .
[Deps Layer]         ← RUN pip install
[Base Layer]         ← FROM python:3.12-slim
```

Changes written in a container never touch lower layers (Copy-on-Write).

### The OCI Specification
Docker conforms to the **Open Container Initiative (OCI)** spec:
- **OCI Image Spec**: defines how an image is packaged (layers + config JSON)
- **OCI Runtime Spec**: defines how to run a container (start, stop, exec, lifecycle hooks)

This means Docker images run on Podman, containerd, or any OCI-compliant runtime.

### The Docker Architecture

```
docker CLI  →  dockerd (Docker daemon)  →  containerd  →  runc
   ↑               ↑                         ↑               ↑
 you type      REST API server           runtime mgr      actually starts
 commands      on /var/run/docker.sock   + image store    the container
```

- **dockerd**: the daemon; handles API, image management, network, volumes
- **containerd**: lower-level runtime manager (pulls images, manages lifecycle)
- **runc**: the actual container starter — calls clone() with namespace flags + setcgroup
- **shim**: one shim process per container; keeps container alive if dockerd restarts

### What Happens When You Run `docker run nginx`

```
1. docker CLI sends POST /containers/create to dockerd
2. dockerd pulls nginx image from registry (if not cached)
3. dockerd creates overlay2 filesystem: layers + writable layer
4. dockerd configures network (veth pair, bridge, NAT rules)
5. dockerd calls containerd to start container
6. containerd calls runc with OCI bundle (config.json + rootfs)
7. runc calls clone() with CLONE_NEWPID | CLONE_NEWNET | CLONE_NEWMNT | ...
8. runc calls execve("/docker-entrypoint.sh") inside the new namespaces
9. Container PID 1 is running
10. runc exits, containerd-shim adopts the container process
```

---

## Key Concepts Reference

| Concept | What It Is | Why It Matters |
|---------|-----------|----------------|
| Namespace | Kernel isolation unit | Containers see only their own resources |
| cgroup | Kernel resource limiter | Containers can't starve each other |
| UnionFS / overlay2 | Layered filesystem | Images are shared; writes are per-container |
| OCI | Open standard | Docker images run anywhere |
| containerd | Runtime manager | What actually manages your containers |
| runc | Container executor | The final binary that calls the kernel |
| shim | Process keeper | Decouples container from daemon restarts |

---

## Lab Exercises

**Exercise 1**: See namespaces in action.
```bash
# Start a container
docker run -d --name ns-test nginx

# Get the container's PID on the host
docker inspect ns-test --format '{{.State.Pid}}'

# List the namespaces for that PID
ls -la /proc/<PID>/ns/

# Compare to your shell's namespaces
ls -la /proc/$$/ns/
# Notice: net, pid, mnt are different — that's the isolation
```

**Exercise 2**: See cgroups enforcing limits.
```bash
# Run a container with a 64MB memory limit
docker run -d --memory=64m --name cgroup-test nginx

# Find the cgroup on the host
cat /sys/fs/cgroup/memory/docker/<container-id>/memory.limit_in_bytes
# Should output: 67108864 (64 * 1024 * 1024)
```

**Exercise 3**: See the layer filesystem.
```bash
# Inspect image layers
docker inspect nginx --format '{{json .RootFS.Layers}}' | python3 -m json.tool

# See where layers live on disk
docker info | grep 'Docker Root Dir'
ls /var/lib/docker/overlay2/
```

**Exercise 4**: Trace the process tree.
```bash
docker run -d --name trace-test nginx
docker inspect trace-test --format '{{.State.Pid}}'

# On host, see the full tree
pstree -p <PID>
# You'll see: containerd-shim → nginx: master → nginx: worker
```

---

## Gotchas / Traps
- Containers share the **host kernel** — a kernel vulnerability affects all containers. This is why VM isolation is sometimes still required for hard multi-tenancy.
- PID 1 inside a container is special: it receives signals directly and must handle SIGTERM to allow graceful shutdown. If your app isn't PID 1, signals may not reach it.
- **Writable layer data is lost when the container is removed.** Use volumes for anything you need to keep.
- `docker stop` sends SIGTERM then waits 10s then sends SIGKILL. If your app ignores SIGTERM, it gets killed hard.
- cgroups v1 and v2 have different paths and semantics. Modern Linux uses v2 (`/sys/fs/cgroup/` flat hierarchy). Older systems use v1 (`/sys/fs/cgroup/memory/`, `/sys/fs/cgroup/cpu/` separate trees).

## Next

→ [[02_INSTALLATION_AND_CLI]] — Install Docker, understand the CLI, configure the daemon
