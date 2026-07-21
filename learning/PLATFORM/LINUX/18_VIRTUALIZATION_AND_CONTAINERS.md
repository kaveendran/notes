# 18 — Virtualization and Containers

## Theory

### Virtualization vs Containers
```
Traditional VM:
┌────────────────────────────────┐
│  App A  │  App B  │  App C    │
├─────────┼─────────┼───────────┤
│  OS A   │  OS B   │  OS C     │
├─────────────────────────────────┤
│         Hypervisor              │
├─────────────────────────────────┤
│      Host OS                    │
├─────────────────────────────────┤
│      Hardware                   │
└─────────────────────────────────┘

Containers:
┌────────────────────────────────┐
│  App A  │  App B  │  App C    │
├─────────┼─────────┼───────────┤
│ libs A  │ libs B  │ libs C    │
├─────────────────────────────────┤
│      Container Runtime          │
├─────────────────────────────────┤
│         Host OS Kernel          │
├─────────────────────────────────┤
│         Hardware                │
└─────────────────────────────────┘
```

### Container Building Blocks

#### Namespaces — Isolation
Each container gets its own view of:
| Namespace | Isolates |
|-----------|----------|
| `pid` | Process IDs |
| `net` | Network interfaces, routing |
| `mnt` | Filesystem mounts |
| `uts` | Hostname |
| `ipc` | IPC: shared memory, semaphores |
| `user` | User/group IDs |
| `cgroup` | cgroup hierarchy |

#### cgroups — Resource Control
cgroups (control groups) limit and meter resources:
- CPU shares and quotas
- Memory limits
- I/O bandwidth
- Network bandwidth

```bash
# View cgroup hierarchy
systemd-cgls                           # tree view
cat /proc/1234/cgroup                  # which cgroups a process is in

# cgroup v2 (modern)
ls /sys/fs/cgroup/
cat /sys/fs/cgroup/system.slice/memory.current
```

---

## KVM — Kernel-based Virtual Machine

```bash
# Check if hardware virtualisation is available
egrep -c '(vmx|svm)' /proc/cpuinfo    # >0 = supported
kvm-ok                                  # install: cpu-checker

# Install KVM
sudo apt install qemu-kvm libvirt-daemon-system virtinst virt-manager
sudo usermod -aG libvirt,kvm $USER
sudo systemctl enable --now libvirtd

# Manage VMs with virsh
virsh list                              # running VMs
virsh list --all                        # all VMs (including stopped)
virsh start myvm                        # start VM
virsh shutdown myvm                     # graceful shutdown
virsh destroy myvm                      # force stop (like poweroff)
virsh reboot myvm                       # reboot
virsh suspend myvm                      # pause
virsh resume myvm                       # resume
virsh info myvm                         # VM info
virsh domifaddr myvm                    # IP address of VM
virsh console myvm                      # connect to console (Ctrl+] to exit)
virsh dumpxml myvm > myvm.xml          # export VM definition

# Create VM from ISO
virt-install \
  --name myvm \
  --memory 2048 \
  --vcpus 2 \
  --disk size=20 \
  --os-variant ubuntu22.04 \
  --cdrom /path/to/ubuntu.iso \
  --network network=default \
  --graphics vnc

# Clone VM
virt-clone --original myvm --name myclone --auto-clone

# Snapshots
virsh snapshot-create-as myvm snap1 "Before upgrade"
virsh snapshot-list myvm
virsh snapshot-revert myvm snap1
virsh snapshot-delete myvm snap1
```

---

## Namespaces — Manual Exploration

```bash
# Create a new network namespace (isolate networking)
sudo ip netns add myns
sudo ip netns list
sudo ip netns exec myns ip link show       # run command inside ns
sudo ip netns exec myns bash               # open shell in ns
sudo ip netns del myns

# Create process with new namespaces
sudo unshare --pid --fork --mount-proc /bin/bash   # new PID namespace
# Inside: ps aux only shows processes in this namespace
exit

# View namespaces of a process
ls -la /proc/1234/ns/                       # symlinks to namespace IDs
lsns                                         # list all namespaces
lsns -t net                                  # network namespaces
```

---

## cgroups — Resource Control (Manual)

```bash
# cgroup v2 (unified)
ls /sys/fs/cgroup/

# Create a cgroup and apply memory limit
sudo mkdir /sys/fs/cgroup/myapp
echo "104857600" | sudo tee /sys/fs/cgroup/myapp/memory.max    # 100MB limit
echo $$ | sudo tee /sys/fs/cgroup/myapp/cgroup.procs           # add current shell

# Move a process
echo 1234 | sudo tee /sys/fs/cgroup/myapp/cgroup.procs

# Check current cgroup limits
cat /sys/fs/cgroup/myapp/memory.current
cat /sys/fs/cgroup/myapp/memory.max
cat /proc/1234/cgroup
```

---

## Docker Essentials (Linux Admin Perspective)

```bash
# Install
sudo apt install docker.io
sudo usermod -aG docker $USER
sudo systemctl enable --now docker

# Basic operations
docker ps                          # running containers
docker ps -a                       # all containers
docker images                      # local images
docker run nginx                   # run nginx (foreground)
docker run -d nginx                # run detached
docker run -d -p 8080:80 nginx    # port mapping
docker run -d --name web nginx    # named container

# Container management
docker stop web
docker start web
docker restart web
docker rm web                      # remove stopped container
docker rm -f web                   # force remove running container
docker logs web                    # container logs
docker logs -f web                 # follow logs
docker exec -it web bash           # shell inside container
docker inspect web                 # detailed info (JSON)
docker stats                       # live resource usage
docker top web                     # processes inside container

# Image management
docker pull ubuntu:22.04
docker build -t myapp:1.0 .
docker tag myapp:1.0 myregistry/myapp:1.0
docker push myregistry/myapp:1.0
docker rmi myapp:1.0               # remove image
docker image prune                 # remove dangling images
docker system prune                # remove everything unused

# Resource limits
docker run -d --memory="512m" --cpus="1.5" nginx
docker run -d --memory="512m" --memory-swap="1g" nginx

# Volumes (persistent data)
docker run -d -v /host/path:/container/path nginx
docker run -d -v myvolume:/data nginx
docker volume ls
docker volume create myvolume
docker volume rm myvolume

# Networking
docker network ls
docker network create mynet
docker run -d --network mynet --name db postgres
docker run -d --network mynet --name web nginx
# Containers on same network can reach each other by name
```

### Docker under the hood
```bash
# Containers are just processes with namespaces + cgroups
docker run -d --name test nginx
docker inspect test | grep Pid        # find the host PID
# That PID is visible in ps aux on the host
# Its namespaces are separate:
ls -la /proc/<PID>/ns/
```

---

## Linux Containers (LXC)

```bash
sudo apt install lxc lxc-utils

lxc-create -t ubuntu -n mycontainer
lxc-start -n mycontainer
lxc-ls --fancy                         # list containers with status
lxc-info -n mycontainer                # container info
lxc-attach -n mycontainer             # shell inside container
lxc-stop -n mycontainer
lxc-destroy -n mycontainer
```

---

## Lab Exercises

**Exercise 1**: Explore namespaces manually.
```bash
# Create isolated shell with own PID namespace
sudo unshare --pid --fork --mount-proc /bin/bash
ps aux              # only sees its own processes
echo "PID 1 is: $(ps aux | head -2 | tail -1 | awk '{print $1}')"
exit
```

**Exercise 2**: Apply cgroup memory limit.
```bash
# Create cgroup
sudo mkdir -p /sys/fs/cgroup/test
echo "10485760" | sudo tee /sys/fs/cgroup/test/memory.max    # 10MB
echo $$ | sudo tee /sys/fs/cgroup/test/cgroup.procs
cat /proc/$$/cgroup
# Try to exceed limit (will get OOM killed):
# python3 -c "x = ' ' * 20 * 1024 * 1024"  # 20MB allocation
```

**Exercise 3**: Docker resource limits.
```bash
docker run -d --name limited \
  --memory="256m" \
  --cpus="0.5" \
  --pids-limit 50 \
  nginx
docker stats limited --no-stream
docker inspect limited | grep -A5 HostConfig | grep -E "Memory|Cpu|Pids"
docker rm -f limited
```

**Exercise 4**: Inspect a running container's internals.
```bash
docker run -d --name inspector nginx
PID=$(docker inspect inspector --format '{{.State.Pid}}')
echo "Host PID: $PID"
ls /proc/$PID/ns/
cat /proc/$PID/cgroup
nsenter -t $PID -m -u -i -n -p -- ps aux    # enter its namespaces
docker rm -f inspector
```

---

## Gotchas / Traps
- **VMs** provide full isolation (separate kernel) — use for untrusted workloads. **Containers** share the kernel — a kernel exploit can escape.
- `docker rm` removes containers; `docker rmi` removes images — easy to confuse.
- `docker run` without `-d` runs in foreground — Ctrl+C stops the container.
- Container IPs are internal (172.x.x.x by default) — expose ports with `-p` for external access.
- cgroups v1 vs v2: modern distros use v2 (unified hierarchy). Many Docker flags work differently.
- KVM requires CPU virtualisation extensions (VMX for Intel, SVM for AMD) — must be enabled in BIOS.
- `virsh destroy` is NOT graceful — it's the equivalent of pulling the power cable.
- Docker volumes are safer than bind mounts for production — they're managed by Docker and have proper lifecycle.
