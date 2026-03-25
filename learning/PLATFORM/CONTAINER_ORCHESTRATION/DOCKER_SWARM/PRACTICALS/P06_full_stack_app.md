# P06 — Full Stack App Deployment

## Goal
Deploy a complete production-like application (Voting App) to Swarm with secrets, networks, volumes, and monitoring.

---

## Architecture

```
Internet
    │
    ▼
[nginx :80]  ← frontend proxy
    │
    ├──► [vote-app :5000]  ← Flask voting UI
    │         │
    │         ▼
    │     [redis]  ← vote queue
    │         │
    │         ▼
    │     [worker]  ← background processor
    │         │
    │         ▼
    │     [postgres]  ← results DB
    │
    └──► [result-app :5001]  ← Node.js results UI
```

---

## Step 1: Prepare secrets

```bash
echo "votingpassword" | docker secret create db_password -
```

## Step 2: Create the stack file

```yaml
# voting-stack.yml
version: "3.8"

services:
  vote:
    image: dockersamples/examplevotingapp_vote
    ports:
      - "5000:80"
    networks:
      - frontend
    deploy:
      replicas: 2
      update_config:
        parallelism: 1
        delay: 10s
      restart_policy:
        condition: on-failure

  redis:
    image: redis:7-alpine
    networks:
      - frontend
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.role == manager
      restart_policy:
        condition: on-failure

  worker:
    image: dockersamples/examplevotingapp_worker
    networks:
      - frontend
      - backend
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure
        delay: 10s
        max_attempts: 5

  db:
    image: postgres:15-alpine
    secrets:
      - db_password
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    volumes:
      - db_data:/var/lib/postgresql/data
    networks:
      - backend
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.role == manager
      restart_policy:
        condition: on-failure

  result:
    image: dockersamples/examplevotingapp_result
    ports:
      - "5001:80"
    networks:
      - backend
    deploy:
      replicas: 1
      update_config:
        parallelism: 1
        delay: 10s
      restart_policy:
        condition: on-failure

  visualizer:
    image: dockersamples/visualizer
    ports:
      - "8080:8080"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.role == manager

networks:
  frontend:
    driver: overlay
  backend:
    driver: overlay
    driver_opts:
      encrypted: "true"

volumes:
  db_data:

secrets:
  db_password:
    external: true
```

## Step 3: Deploy

```bash
docker stack deploy -c voting-stack.yml voting
```

## Step 4: Monitor deployment

```bash
# Watch all services come up
watch docker stack ps voting

# Once ready:
docker stack services voting
```

## Step 5: Test

```bash
# Vote
open http://localhost:5000

# See results
open http://localhost:5001

# See distribution
open http://localhost:8080
```

## Step 6: Scale vote service

```bash
docker service scale voting_vote=4
docker service ps voting_vote
```

## Step 7: Perform rolling update

```bash
# Simulate updating vote app
docker service update \
  --image dockersamples/examplevotingapp_vote \
  --update-parallelism 1 \
  --update-delay 10s \
  voting_vote

# Watch logs
docker service logs -f voting_vote
```

## Step 8: Drain a node (maintenance simulation)

```bash
# If you have multiple nodes:
docker node update --availability drain <worker-node>
docker stack ps voting  # Tasks moved to other nodes

# Bring back
docker node update --availability active <worker-node>
```

## Step 9: Clean up

```bash
docker stack rm voting
docker secret rm db_password
docker volume rm voting_db_data
```

---

## What You Practiced
- Multi-service stack deployment
- Network isolation (frontend/backend)
- Secrets management
- Volume persistence
- Placement constraints
- Rolling updates
- Scaling

## Next Steps
Congratulations — you've mastered Docker Swarm!
→ Move to `KUBERNETES/01_INTRO.md`
