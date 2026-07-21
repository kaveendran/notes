# 06 — Networking

## Theory

### Docker's Network Drivers

| Driver | Isolation | Use Case |
|--------|-----------|---------|
| `bridge` | Containers isolated from host network, connected to each other via NAT | Default; single-host development |
| `host` | Container shares host network namespace (no isolation) | Performance-critical; port publishing overhead removed |
| `none` | No networking at all | Security sandboxes, batch jobs |
| `overlay` | Multi-host networking via VXLAN | Docker Swarm, multi-node clusters |
| `macvlan` | Container gets its own MAC/IP on physical network | Legacy apps needing direct L2 access |
| `ipvlan` | Like macvlan, but L3-only | Same host MAC, multiple IPs |

### The Default Bridge Network (`docker0`)

When you `docker run` without specifying a network, the container joins `docker0`:

```
Host:
  eth0 (192.168.1.100) ← physical NIC
  docker0 (172.17.0.1) ← bridge created by Docker

Containers:
  container1: 172.17.0.2 ↔ veth pair ↔ docker0
  container2: 172.17.0.3 ↔ veth pair ↔ docker0
```

Each container gets a **virtual ethernet pair (veth)**: one end inside the container (usually `eth0`), one end attached to the bridge on the host.

**NAT and port publishing**:
```
-p 8080:80
  → iptables DNAT rule: traffic to host:8080 → container:80
```

Docker manages iptables rules automatically for `docker run -p`. You can see them with `iptables -t nat -L -n -v`.

### The Default Bridge Limitation: No DNS
Containers on the **default bridge** (`docker0`) cannot resolve each other by container name. They can only reach each other by IP.

```bash
# On default bridge — names don't resolve
docker run -d --name svc1 nginx
docker run -it --rm busybox ping svc1   # FAILS — name unknown
```

### User-Defined Bridge Networks
Create your own bridge network and containers get **automatic DNS**:

```bash
docker network create mynet

docker run -d --name backend --network mynet mybackend
docker run -d --name frontend --network mynet myfrontend

# Now frontend can reach backend by name
docker exec frontend curl http://backend:8080   # works!
```

User-defined bridge benefits:
- **Embedded DNS**: containers resolve each other by name
- **Network isolation**: containers on `mynet` cannot reach containers on `mynet2`
- **Scope control**: you choose which containers can communicate

### Network Commands

```bash
# List networks
docker network ls

# Create a network
docker network create mynet
docker network create --driver bridge --subnet 10.10.0.0/24 --gateway 10.10.0.1 mynet

# Inspect network (see connected containers + IPs)
docker network inspect mynet

# Connect a running container to a network
docker network connect mynet CONTAINER

# Disconnect
docker network disconnect mynet CONTAINER

# Remove
docker network rm mynet

# Clean up unused networks
docker network prune
```

### Host Network

```bash
# Container uses host network stack directly
docker run --network host nginx
# nginx listens on port 80 of the host directly — no NAT, no port mapping
```

Use cases:
- Monitoring tools that need to see host-level network stats
- Applications needing lowest possible latency
- **Not available on Mac/Windows** (Docker Desktop uses a VM — host is the VM, not your laptop)

### Port Publishing Options

```bash
-p 80:80              # host all interfaces:80 → container:80
-p 127.0.0.1:80:80   # localhost only → container:80 (more secure)
-p 80                 # random host port → container:80 (find with docker port)
-P                    # publish all EXPOSE'd ports to random host ports

docker port CONTAINER  # list port mappings
```

### Container-to-Container Communication
Best practice: don't use `-p` for inter-container communication. Use a shared network instead.

```
Bad:  container A → host:8080 → container B      (leaves the host and back)
Good: container A → backend:8080 (direct via bridge, no host round-trip)
```

### DNS Resolution Inside Containers

```bash
docker exec CONTAINER cat /etc/resolv.conf
# nameserver 127.0.0.11   ← Docker's embedded DNS server
# options ndots:0

# The embedded DNS at 127.0.0.11 resolves:
# - container names on the same network
# - service names in Docker Compose
# - falls back to daemon's upstream DNS (8.8.8.8 by default)
```

### Network Namespaces and veth Pairs
```bash
# On the host: see all veth pairs
ip link show type veth

# See which veth belongs to which container
docker inspect CONTAINER --format '{{.NetworkSettings.SandboxKey}}'
# The sandbox is the network namespace file

# Enter the container's network namespace from host
docker inspect CONTAINER --format '{{.State.Pid}}'
nsenter -t <PID> -n ip addr   # see container's network from host perspective
```

---

## Key Commands Reference

| Command | Purpose |
|---------|---------|
| `docker network create` | Create user-defined network |
| `docker network ls` | List networks |
| `docker network inspect` | Show connected containers + IPs |
| `docker network connect` | Attach running container to network |
| `docker network prune` | Remove unused networks |
| `docker port CONTAINER` | Show published port mappings |
| `nsenter -t PID -n` | Enter container network namespace from host |

---

## Lab Exercises

**Exercise 1**: Default bridge vs user-defined bridge DNS.
```bash
# Default bridge — no DNS
docker run -d --name no-dns-test nginx
docker run -it --rm busybox ping no-dns-test   # fails
docker rm -f no-dns-test

# User-defined — DNS works
docker network create dns-test-net
docker run -d --name with-dns-test --network dns-test-net nginx
docker run -it --rm --network dns-test-net busybox ping with-dns-test   # works!
docker rm -f with-dns-test
docker network rm dns-test-net
```

**Exercise 2**: Network isolation between networks.
```bash
docker network create net-a
docker network create net-b

docker run -d --name in-a --network net-a nginx
docker run -d --name in-b --network net-b nginx

# in-b cannot reach in-a (different networks)
docker exec in-b sh -c "wget -qO- http://in-a" 2>&1   # should fail

docker rm -f in-a in-b
docker network rm net-a net-b
```

**Exercise 3**: A container on two networks.
```bash
docker network create frontend-net
docker network create backend-net

docker run -d --name api --network backend-net myapp
docker network connect frontend-net api   # API can now reach both networks
```

**Exercise 4**: Inspect iptables rules created by Docker.
```bash
docker run -d --name port-test -p 9090:80 nginx
sudo iptables -t nat -L DOCKER -n -v | grep 9090
# You'll see the DNAT rule Docker created
docker rm -f port-test
```

---

## Gotchas / Traps
- **Default bridge has no DNS**: classic gotcha for beginners. `docker-compose` always uses user-defined networks — that's why service names resolve automatically in Compose but not in manual `docker run` without `--network`.
- `-p 80:80` binds to `0.0.0.0:80` — all interfaces, including public ones. If your host has a public IP, the port is exposed to the internet. Use `-p 127.0.0.1:80:80` for local-only.
- Containers on the **same user-defined network** can communicate without port publishing. You don't need `-p` for internal services.
- `--network host` doesn't work the same on macOS/Windows — Docker Desktop has a VM, so "host" is the VM's network, not your laptop's.
- Docker modifies iptables directly. If you also manage iptables manually, Docker's rules can conflict. Check `/etc/docker/daemon.json` for `"iptables": false` if you want to manage iptables yourself (then you must set up port NAT manually).

## Next

→ [[07_DOCKERFILE_DEEP_DIVE]] — Every Dockerfile instruction, build context, .dockerignore
