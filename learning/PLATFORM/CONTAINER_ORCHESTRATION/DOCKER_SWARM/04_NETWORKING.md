# 04 — Docker Swarm: Overlay Networking

## Network Types in Swarm

| Network Type | Scope | Use Case |
|-------------|-------|----------|
| `bridge` | Single host | Local dev only |
| `overlay` | Multi-host | Service-to-service in swarm |
| `ingress` | Multi-host | External traffic routing (auto-created) |
| `host` | Single host | Performance-critical (no isolation) |

---

## Overlay Networks

Overlay networks use **VXLAN** to create a virtual network tunnel across physical hosts.

```
Host A (192.168.1.10)          Host B (192.168.1.20)
┌──────────────────┐           ┌──────────────────┐
│  container-1     │           │  container-2     │
│  10.0.0.2        │◄─────────►│  10.0.0.3        │
│  overlay: app-net│           │  overlay: app-net│
└──────────────────┘           └──────────────────┘
        │                               │
   VXLAN tunnel over physical network
```

### Create an overlay network
```bash
docker network create \
  --driver overlay \
  --subnet 10.0.1.0/24 \
  app-network

# With encryption (encrypts data-plane traffic)
docker network create \
  --driver overlay \
  --opt encrypted \
  secure-network
```

### Attach services to overlay network
```bash
docker service create \
  --name web \
  --network app-network \
  nginx

docker service create \
  --name api \
  --network app-network \
  myapi:latest
```

Now `web` can reach `api` simply by using the service name: `http://api:3000`

---

## Service Discovery & DNS

Swarm provides **built-in DNS** — services can reach each other by name.

```
┌─────────────────────────────────┐
│  app-network overlay            │
│                                 │
│  web  ──── DNS ──► api:3000    │
│        "api" resolves to VIP    │
│                                 │
│  api VIP: 10.0.1.5             │
│    ├── task 1: 10.0.1.6        │
│    ├── task 2: 10.0.1.7        │
│    └── task 3: 10.0.1.8        │
└─────────────────────────────────┘
```

### Virtual IP (VIP) — Default Load Balancing
- Each service gets a **stable VIP** (Virtual IP)
- DNS resolves service name → VIP
- VIP load-balances requests across all healthy replicas
- VIP doesn't change even as replicas come and go

### DNS Round Robin (DNSRR)
Alternative: DNS resolves to all individual task IPs directly:
```bash
docker service create \
  --name api \
  --endpoint-mode dnsrr \
  myapi:latest
```

---

## Ingress Network (External Traffic)

The `ingress` overlay network is **automatically created** when you init a swarm. It handles routing mesh — published ports are accessible on **any node**, regardless of which node runs the container.

```
External client → ANY node:80
                        ↓
              Routing Mesh (ingress)
                        ↓
         Load balanced across all replicas
```

```bash
# Publish port — accessible on ALL nodes
docker service create \
  --name web \
  --publish 80:80 \        # ingress mode (default)
  nginx

# Host mode — port published only on node running the task
docker service create \
  --name web \
  --publish mode=host,published=80,target=80 \
  nginx
```

---

## Connecting Multiple Networks

Services can belong to multiple networks:

```bash
# Frontend network (web-facing)
docker network create --driver overlay frontend-net

# Backend network (database-facing, isolated)
docker network create --driver overlay backend-net

# API service bridges both
docker service create \
  --name api \
  --network frontend-net \
  --network backend-net \
  myapi:latest

# DB only on backend (no external exposure)
docker service create \
  --name db \
  --network backend-net \
  postgres:15
```

---

## Network Inspection

```bash
# List networks
docker network ls

# Inspect network (shows containers/tasks attached)
docker network inspect app-network

# Inspect with format
docker network inspect app-network --format '{{json .IPAM.Config}}'
```

---

## Ports Reference

| Port | Protocol | Purpose |
|------|----------|---------|
| 2377 | TCP | Cluster management (manager only) |
| 7946 | TCP/UDP | Node communication |
| 4789 | UDP | Overlay network (VXLAN) |

---

## Next Steps
→ `05_STORAGE.md` — Volumes and persistent storage in Swarm
