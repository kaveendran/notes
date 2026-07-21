# 04 — Container Lifecycle

## Theory

### Container States

```
         docker create
  ──────────────────────→  [Created]
                                │ docker start
                                ↓
                           [Running] ←─── docker restart
                           /       \
          docker stop/kill           container exits
                 ↓                       ↓
            [Stopped]              [Exited] (with exit code)
                 │                       │
          docker start           docker start (if exitcode 0)
                 │                       │
                 └──────────────────────→

  docker rm removes Stopped/Exited containers
  docker run = docker create + docker start
```

### Exit Codes
| Code | Meaning |
|------|---------|
| 0 | Process exited normally (success) |
| 1 | General error in application |
| 126 | Command found but not executable |
| 127 | Command not found |
| 137 | Killed by signal 9 (SIGKILL) — often OOM |
| 139 | Segfault (signal 11) |
| 143 | Killed by signal 15 (SIGTERM — graceful stop) |

Exit code = 128 + signal number for signal-terminated processes.

### Signals and Graceful Shutdown

`docker stop` sends **SIGTERM** to PID 1 inside the container, waits 10 seconds (configurable), then sends **SIGKILL**.

The critical rule: **your app must handle SIGTERM**. If it doesn't, it gets killed hard — connections drop, data may be lost.

```python
# Python: handle SIGTERM gracefully
import signal, sys

def handle_sigterm(sig, frame):
    print("Shutting down gracefully...")
    # close DB connections, flush buffers, etc.
    sys.exit(0)

signal.signal(signal.SIGTERM, handle_sigterm)
```

```javascript
// Node.js: handle SIGTERM
process.on('SIGTERM', () => {
    server.close(() => process.exit(0));
});
```

### PID 1 Problem
In a container, PID 1 is special:
- It receives signals directly
- It must reap zombie child processes

If you run `CMD ["python", "app.py"]`, Python becomes PID 1. That's fine for signals. But if Python spawns children and doesn't reap them, zombies accumulate.

Solutions:
```dockerfile
# Option 1: use tini as init system (reaps zombies + forwards signals)
FROM debian:bookworm-slim
RUN apt-get install -y tini
ENTRYPOINT ["/usr/bin/tini", "--"]
CMD ["python", "app.py"]

# Option 2: Docker has --init flag
docker run --init myapp

# Option 3: use exec form (no shell wrapper — app becomes PID 1 directly)
CMD ["python", "app.py"]        # exec form - correct
CMD python app.py               # shell form - sh becomes PID 1, signals may not reach python
```

### Restart Policies

```bash
docker run --restart=POLICY myapp
```

| Policy | Behavior |
|--------|---------|
| `no` (default) | Never restart |
| `always` | Always restart, including on daemon start |
| `unless-stopped` | Restart always, but not if manually stopped |
| `on-failure[:N]` | Restart on non-zero exit, optionally max N times |

Production rule: use `unless-stopped` for long-lived services. Use `on-failure:3` for batch jobs.

### `docker exec` Patterns

```bash
# Open interactive shell
docker exec -it CONTAINER bash
docker exec -it CONTAINER sh    # if bash not available

# Run command and capture output
docker exec CONTAINER cat /app/config.json

# Run as different user
docker exec -u root CONTAINER bash
docker exec -u 1000 CONTAINER id

# Set environment variables
docker exec -e DEBUG=true CONTAINER python debug.py

# In working directory
docker exec -w /app CONTAINER ls -la
```

### Container Inspection

```bash
# Full metadata (JSON)
docker inspect CONTAINER

# Extract specific fields
docker inspect CONTAINER --format '{{.State.Status}}'
docker inspect CONTAINER --format '{{.State.ExitCode}}'
docker inspect CONTAINER --format '{{.NetworkSettings.IPAddress}}'
docker inspect CONTAINER --format '{{.Mounts}}'
docker inspect CONTAINER --format '{{.Config.Env}}'
docker inspect CONTAINER --format '{{json .HostConfig.PortBindings}}' | python3 -m json.tool

# Process list inside container
docker top CONTAINER

# Resource usage (one-shot)
docker stats CONTAINER --no-stream

# Live resource usage (all containers)
docker stats
```

### Copying Files

```bash
# Copy from container to host
docker cp CONTAINER:/app/logs/app.log ./

# Copy from host to container
docker cp ./config.json CONTAINER:/app/config.json

# Works with directories too
docker cp CONTAINER:/app/data ./data-backup/
```

---

## Key Commands Reference

| Command | Purpose |
|---------|---------|
| `docker run --restart=unless-stopped` | Auto-restart production container |
| `docker run --init` | Add tini init process |
| `docker stop -t 30` | Give 30s for graceful shutdown |
| `docker kill -s SIGUSR1` | Send custom signal |
| `docker wait CONTAINER` | Block until container exits, print exit code |
| `docker pause / unpause` | Freeze/unfreeze container (SIGSTOP to cgroup) |
| `docker update` | Change resource limits on running container |

---

## Lab Exercises

**Exercise 1**: Observe graceful shutdown timing.
```bash
docker run -d --name slow-stop --stop-timeout 30 nginx
time docker stop slow-stop   # nginx handles SIGTERM quickly
docker rm slow-stop

# Now test with a process that ignores SIGTERM:
docker run -d --name bad-stop alpine sh -c "trap '' TERM; sleep 1000"
time docker stop bad-stop    # takes 10 seconds (default timeout)
docker rm bad-stop
```

**Exercise 2**: Observe exit codes.
```bash
docker run --rm alpine sh -c "exit 0"; echo "Exit: $?"
docker run --rm alpine sh -c "exit 1"; echo "Exit: $?"
docker run --rm alpine sh -c "kill -9 $$"; echo "Exit: $?"   # 137
```

**Exercise 3**: Restart policy in action.
```bash
docker run -d --name crash-test --restart=on-failure:3 \
  alpine sh -c "sleep 2 && exit 1"

# Watch it restart and eventually give up
watch docker ps -a   # observe Restart count
docker rm -f crash-test
```

**Exercise 4**: PID 1 and signal handling.
```bash
# Shell form — sh becomes PID 1, signal to sh not python
docker run -d --name shell-form alpine sh -c "sleep 1000"
docker exec shell-form ps aux   # PID 1 is sh

# Exec form — sleep becomes PID 1
docker run -d --name exec-form alpine sleep 1000
docker exec exec-form ps aux    # PID 1 is sleep
docker rm -f shell-form exec-form
```

---

## Gotchas / Traps
- `docker stop` default timeout is 10s. For slow-starting apps or apps with in-flight requests, increase it: `docker stop -t 60 CONTAINER`.
- Using shell form (`CMD python app.py`) means sh wraps your command. SIGTERM goes to sh, which may or may not forward it to python. Always use exec form: `CMD ["python", "app.py"]`.
- `docker restart` is **stop + start** with the same container. It does NOT recreate the container — env vars, volumes, and network config stay the same.
- `docker rm` on a running container fails. Use `docker rm -f` or stop first.
- `docker exec` creates a new process inside the container's namespaces but does NOT affect PID 1. If PID 1 dies, all exec'd processes also die.

## Next

→ [[05_VOLUMES_AND_STORAGE]] — Persistence, volumes, bind mounts, tmpfs
