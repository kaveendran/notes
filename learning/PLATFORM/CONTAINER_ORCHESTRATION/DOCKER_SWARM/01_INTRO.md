# 01 — Docker Swarm: Introduction & Core Concepts

## What is Docker Swarm?

Docker Swarm is Docker's **native clustering and orchestration** tool. It turns a pool of Docker hosts into a single virtual Docker host, allowing you to deploy and manage containers across multiple machines as if they were one .

what is host :: machines that running docker services 

> Think of it as: Docker Compose for multiple machines.

---

## Why Swarm? (vs just Docker Compose)

| Feature | Docker Compose | Docker Swarm |
|---------|---------------|--------------|
| Multi-host | No | Yes |
| Service scaling | Manual | Built-in |
| Rolling updates | No | Yes |
| Health checks + auto-restart | Basic | Advanced |
| Secrets management | No | Yes |
| Load balancing | No | Built-in |
| High availability | No | Yes |

---

## Core Architecture

```
┌─────────────────────────────────────────────┐
│                  SWARM CLUSTER               │
│                                              │
│  ┌──────────────┐    ┌──────────────────┐   │
│  │  MANAGER NODE │    │  MANAGER NODE    │   │
│  │  (leader)    │    │  (standby)       │   │
│  └──────┬───────┘    └──────────────────┘   │
│         │  Raft Consensus                    │
│  ┌──────▼───────────────────────────────┐   │
│  │           WORKER NODES               │   │
│  │  ┌────────┐ ┌────────┐ ┌────────┐   │   │
│  │  │ Node 1 │ │ Node 2 │ │ Node 3 │   │   │
│  │  └────────┘ └────────┘ └────────┘   │   │
│  └──────────────────────────────────────┘   │
└─────────────────────────────────────────────┘
```

---

## Key Concepts

### 1. Node
A machine (VM or physical) participating in the swarm.
- **Manager Node**: Orchestrates the swarm — schedules tasks, maintains cluster state, handles API
- **Worker Node**: Executes tasks (runs containers). Does NOT participate in orchestration decisions

### 2. Service
The definition of tasks to execute in the swarm. A service specifies:
- Docker image to use
- Number of replicas
- Port mappings
- Update configuration
- Resource limits

```bash
# Create a service
docker service create --name web --replicas 3 -p 80:80 nginx
```

### 3. Task
A single instance of a container running as part of a service. Swarm schedules tasks across available worker nodes.

```
Service: web (replicas=3)
  ├── Task 1 → Node 1 (container running)
  ├── Task 2 → Node 2 (container running)
  └── Task 3 → Node 3 (container running)
```

### 4. Stack
A group of interrelated services that share dependencies — defined in a `docker-compose.yml` file deployed to the swarm.

what is stack ???

set of interconnected services like complete microservices  that need to coordinate together.
in compose files we define the stack chunks to define the swarm usage 

### 5. Overlay Network
A distributed network that connects containers across multiple Docker hosts within the swarm.

---

## Raft Consensus Protocol

Managers use **Raft** to maintain a consistent view of cluster state.

- Requires a **quorum** (majority) of managers to be available
- Formula: `quorum = (N/2) + 1`

| Managers | Quorum | Fault Tolerance |
|----------|--------|-----------------|
| 1 | 1 | 0 |
| 3 | 2 | 1 |
| 5 | 3 | 2 |
| 7 | 4 | 3 |

> Best practice: Use 3 or 5 managers. Never use even numbers.


? what happen when a manager node dies 

the other nodes will know that ping mechnism failed so they will do the Quorum again and select the leader and work again 

---

## Swarm vs Kubernetes — When to Use Which?

| Use Case | Swarm | Kubernetes |
|----------|-------|------------|
| Simple deployments | Best | Overkill |
| Small-medium teams | Best | Complex setup |
| Already using Docker Compose | Natural migration | Needs rewrite |
| Large scale / complex routing | Limited | Best |
| Multi-tenant environments | Limited | Best |
| Enterprise / cloud-native | Limited | Industry standard |

---

## Mental Model

```
Docker CLI → Swarm Manager API
                    ↓
             Scheduler (Raft)
                    ↓
        Dispatches tasks to Workers
                    ↓
         Workers run containers
```

---

## Next Steps
→ `02_SETUP.md` — Initialize your first swarm cluster
