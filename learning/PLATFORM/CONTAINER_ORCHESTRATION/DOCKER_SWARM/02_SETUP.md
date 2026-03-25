# 02 — Docker Swarm: Setup & Cluster Initialization

## Prerequisites
- Docker installed on all nodes (same version recommended)
- Nodes can communicate over the network
- Ports open: `2377` (cluster mgmt), `7946` (node comm), `4789` (overlay network)

---

## Single-Node Swarm (Local Dev)

```bash
# Initialize swarm on your machine
docker swarm init

# Output shows join token:
# Swarm initialized: current node (xyz) is now a manager.
# To add a worker to this swarm, run:
#   docker swarm join --token SWMTKN-1-xxx <manager-ip>:2377
```

That's it — you now have a single-node swarm.

---

## Multi-Node Swarm Setup

### Step 1: Initialize on the manager
```bash
# On manager node (use the actual IP of this machine)
docker swarm init --advertise-addr 192.168.1.10

# Save the join token shown in output!
```

### Step 2: Get join tokens
```bash
# Get worker join token
docker swarm join-token worker

# Get manager join token (for adding more managers)
docker swarm join-token manager
```

### Step 3: Join worker nodes
```bash
# Run this on each worker node
docker swarm join \
  --token SWMTKN-1-49nj1cmql0jkz5s954yi3oex3nedyz0fb0xx14ie39trtnypr1-8vxv8rssmk743ojnwacrr2e7c \
  192.168.1.10:2377
```

### Step 4: Join additional managers (HA setup)
```bash
# Run this on nodes you want as managers
docker swarm join \
  --token SWMTKN-1-49nj1cmql0jkz5s954yi3oex3nedyz0fb0xx14ie39trtnypr1-manager-token \
  192.168.1.10:2377
```

---

## Verify Cluster State

```bash
# List all nodes
docker node ls

# Output:
# ID        HOSTNAME    STATUS    AVAILABILITY    MANAGER STATUS
# abc123 *  manager-1   Ready     Active          Leader
# def456    worker-1    Ready     Active
# ghi789    worker-2    Ready     Active

# Inspect a node
docker node inspect worker-1 --pretty

# Check swarm info
docker info | grep -A 10 Swarm
```

---

## Node Management

```bash
# Promote worker to manager
docker node promote worker-1

# Demote manager to worker
docker node demote manager-2

# Drain a node (move workloads off, for maintenance)
docker node update --availability drain worker-1

# Bring node back
docker node update --availability active worker-1

# Remove a node from swarm
docker node rm worker-1  # (node must be drained first)

# Leave swarm (run on the node itself)
docker swarm leave           # worker
docker swarm leave --force   # manager
```

---

## Using Play With Docker (No VMs Needed)

For practice without setting up VMs:
1. Go to: https://labs.play-with-docker.com
2. Click "Add New Instance" (creates a node)
3. Add 3 instances → initialize swarm on one → join others

---

## Swarm Labels (Node Constraints)

Labels let you control where services are scheduled:

```bash
# Add label to a node
docker node update --label-add env=production worker-1
docker node update --label-add disk=ssd worker-2

# Deploy service to nodes with specific label
docker service create \
  --name db \
  --constraint 'node.labels.disk==ssd' \
  postgres:15
```

---

## Locking the Swarm (Security)

Auto-lock prevents managers from automatically rejoining after restart:

```bash
# Enable auto-lock
docker swarm update --autolock=true

# Save the unlock key shown!
# SWMKEY-1-WuYH/IX284+lRcXuoVf38viIDK3HJEKY13RJVZ35IXA=

# Unlock after manager restarts
docker swarm unlock
# Enter unlock key when prompted
```

---

## Common Issues

| Problem | Cause | Fix |
|---------|-------|-----|
| Cannot join swarm | Port 2377 blocked | Open firewall port |
| Node shows as Down | Network issue | Check connectivity |
| No leader elected | < quorum managers | Add managers |
| Token expired | Tokens don't expire | Use `join-token` to re-display |

---

## Next Steps
→ `03_SERVICES.md` — Creating and managing services
