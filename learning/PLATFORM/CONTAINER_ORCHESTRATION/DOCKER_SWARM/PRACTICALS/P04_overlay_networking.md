# P04 — Overlay Networking

## Goal
Create isolated overlay networks, connect services across them, and verify service discovery.

---

## Lab Steps

### 1. Create overlay networks
```bash
# Public-facing network
docker network create --driver overlay frontend

# Internal network (isolated)
docker network create --driver overlay backend
```

### 2. Deploy services with network isolation

```bash
# Web server — on frontend only
docker service create \
  --name web \
  --replicas 2 \
  --network frontend \
  --publish 8080:80 \
  nginx:alpine

# API — bridges both networks
docker service create \
  --name api \
  --replicas 2 \
  --network frontend \
  --network backend \
  mendhak/http-https-echo:31

# Database — backend only (no public access)
docker service create \
  --name db \
  --replicas 1 \
  --network backend \
  postgres:15-alpine \
  -e POSTGRES_PASSWORD=secret
```

### 3. Verify network isolation
```bash
# Find a container running in the api service
docker ps --filter name=api

# Exec into it
docker exec -it <container-id> sh

# Can reach db (same network)
ping db
nslookup db
curl http://db:5432  # will fail gracefully (not HTTP) but DNS resolves

# Can reach web (same network)
curl http://web

# Exit container
exit
```

### 4. Verify db is NOT reachable from web
```bash
# Exec into a web container
docker exec -it <web-container-id> sh

# This should FAIL — web is not on backend network
ping db
nslookup db
exit
```

### 5. Inspect network details
```bash
docker network inspect frontend
docker network inspect backend
# Shows connected services, IP ranges, tasks
```

### 6. DNS resolution test
```bash
docker exec -it <api-container> sh
# Try all DNS names:
nslookup api      # → VIP (load-balanced)
nslookup db
nslookup web
exit
```

### 7. Clean up
```bash
docker service rm web api db
docker network rm frontend backend
```

---

## Bonus: Encrypted Network
```bash
docker network create \
  --driver overlay \
  --opt encrypted \
  secure-backend

# Data-plane traffic between containers is encrypted (AES-256)
```

---

## Checkpoint Questions
- [ ] Why can't the `web` service reach `db`?
- [ ] What is the DNS name format for services in a swarm?
- [ ] What is the difference between ingress network and overlay network?
- [ ] When would you use `--opt encrypted`?
