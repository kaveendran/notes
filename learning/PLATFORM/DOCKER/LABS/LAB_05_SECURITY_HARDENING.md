# Lab 05 — Container Security Hardening

Parent: [[00_LAB_INDEX]]
Prev: [[LAB_04_PRIVATE_REGISTRY_AND_SIGNING]]
Next: [[LAB_06_CICD_WITH_CACHING]]

---

## What You'll Build

Take a default container and progressively harden it across 6 security controls, measuring what each one blocks. You'll also scan before and after to see CVE reduction.

---

## The Baseline (Insecure)

```bash
# Our "default" setup — runs as root, no limits, no restrictions
docker run -d \
  --name insecure \
  -e DB_PASSWORD=supersecret \
  -p 8080:80 \
  nginx:latest

echo "=== BASELINE SECURITY AUDIT ==="

# 1. Check user
docker exec insecure id
# uid=0(root) — BAD

# 2. Check capabilities
docker exec insecure cat /proc/1/status | grep Cap
# CapEff: large set — BAD

# 3. Check writable filesystem
docker exec insecure sh -c "echo test > /usr/test && echo 'wrote to /usr — BAD'"

# 4. Check environment secrets
docker inspect insecure | grep -i password
# DB_PASSWORD visible — BAD

# 5. Scan for CVEs
trivy image nginx:latest --severity HIGH,CRITICAL | tail -15

docker rm -f insecure
```

---

## Hardening Control 1: Non-Root User

```dockerfile
# secure.Dockerfile
FROM nginx:1.25-alpine

# Create non-root user
RUN addgroup -S -g 1001 appgroup \
    && adduser -S -u 1001 -G appgroup -H appuser

# nginx needs to write to certain dirs — fix ownership
RUN chown -R appuser:appgroup \
    /var/cache/nginx \
    /var/log/nginx \
    /etc/nginx/conf.d

# Update nginx config to not use privileged port
COPY <<'EOF' /etc/nginx/conf.d/default.conf
server {
    listen 8080;
    root /usr/share/nginx/html;
    index index.html;
    location /health { return 200 "ok\n"; }
}
EOF

USER 1001
EXPOSE 8080
```

```bash
docker build -f secure.Dockerfile -t nginx-hardened:v1 .
docker run -d --name hardened-v1 -p 8080:8080 nginx-hardened:v1

docker exec hardened-v1 id   # uid=1001(appuser)
docker exec hardened-v1 sh -c "touch /usr/test" 2>&1   # permission denied

docker rm -f hardened-v1
```

---

## Hardening Control 2: Drop Capabilities

```bash
docker run -d \
  --name hardened-v2 \
  --user 1001:1001 \
  --cap-drop ALL \
  --cap-add NET_BIND_SERVICE \
  -p 8080:80 \
  nginx:alpine

# Verify reduced capabilities
docker exec hardened-v2 cat /proc/1/status | grep CapEff
# Should show much smaller number than baseline

# Test: can't do raw sockets (NET_RAW dropped)
docker exec hardened-v2 ping 8.8.8.8 2>&1   # permission denied

docker rm -f hardened-v2
```

---

## Hardening Control 3: Read-Only Filesystem

```bash
docker run -d \
  --name hardened-v3 \
  --user 1001:1001 \
  --cap-drop ALL \
  --read-only \
  --tmpfs /tmp \
  --tmpfs /run \
  --tmpfs /var/cache/nginx \
  --tmpfs /var/log/nginx \
  -p 8080:80 \
  nginx:alpine

# Test: can't write to any persistent location
docker exec hardened-v3 sh -c "echo test > /usr/test" 2>&1   # read-only
docker exec hardened-v3 sh -c "echo test > /tmp/test && cat /tmp/test"  # tmpfs works

# Verify nginx works
curl http://localhost:8080

docker rm -f hardened-v3
```

---

## Hardening Control 4: No New Privileges

```bash
docker run -d \
  --name hardened-v4 \
  --user 1001:1001 \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  --read-only \
  --tmpfs /tmp \
  -p 8080:80 \
  nginx:alpine

# Verify security options
docker inspect hardened-v4 --format '{{.HostConfig.SecurityOpt}}'
# [no-new-privileges]

docker rm -f hardened-v4
```

---

## Hardening Control 5: Resource Limits

```bash
docker run -d \
  --name hardened-v5 \
  --user 1001:1001 \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  --read-only \
  --tmpfs /tmp \
  --memory=128m \
  --memory-swap=128m \
  --cpus=0.5 \
  --pids-limit=50 \
  -p 8080:80 \
  nginx:alpine

# Verify limits
docker inspect hardened-v5 --format '{{.HostConfig.Memory}}'    # 134217728 (128MB)
docker inspect hardened-v5 --format '{{.HostConfig.PidsLimit}}'  # 50
docker stats hardened-v5 --no-stream

docker rm -f hardened-v5
```

---

## Hardening Control 6: Seccomp Profile

```bash
# Use a restricted seccomp profile
cat > /tmp/nginx-seccomp.json << 'EOF'
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "syscalls": [
    {
      "names": [
        "accept4", "access", "arch_prctl", "bind", "brk", "capget",
        "chdir", "clone", "close", "connect", "dup", "dup2", "epoll_create",
        "epoll_ctl", "epoll_wait", "eventfd2", "execve", "exit", "exit_group",
        "fchdir", "fcntl", "fstat", "futex", "getcwd", "getdents64", "getegid",
        "geteuid", "getgid", "getgroups", "getpid", "getppid", "getrlimit",
        "getsockname", "getsockopt", "gettid", "getuid", "ioctl", "kill",
        "listen", "lstat", "mmap", "mprotect", "munmap", "nanosleep",
        "open", "openat", "pipe", "pipe2", "poll", "prctl", "pread64",
        "prlimit64", "read", "readlink", "readv", "recvfrom", "recvmsg",
        "rename", "rt_sigaction", "rt_sigprocmask", "rt_sigreturn",
        "sendmsg", "sendto", "setgid", "setgroups", "setsockopt", "setuid",
        "shmat", "shmctl", "shmdt", "shmget", "sigaltstack", "socket",
        "stat", "statfs", "sysinfo", "tgkill", "umask", "uname",
        "unlink", "wait4", "write", "writev"
      ],
      "action": "SCMP_ACT_ALLOW"
    }
  ]
}
EOF

docker run -d \
  --name hardened-final \
  --user 1001:1001 \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  --security-opt seccomp=/tmp/nginx-seccomp.json \
  --read-only \
  --tmpfs /tmp:/tmp:size=32m \
  --memory=128m \
  --memory-swap=128m \
  --cpus=0.5 \
  --pids-limit=50 \
  -p 8080:80 \
  nginx:alpine

curl http://localhost:8080   # should still work
docker inspect hardened-final --format '{{.HostConfig.SecurityOpt}}'

docker rm -f hardened-final
```

---

## Full Hardened Compose Config

```yaml
services:
  nginx:
    image: nginx:1.25-alpine
    user: "1001:1001"
    read_only: true
    tmpfs:
      - /tmp:size=32m
      - /var/cache/nginx:size=64m
      - /var/log/nginx:size=32m
      - /run:size=8m
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 128M
    ports:
      - "127.0.0.1:8080:80"   # localhost only
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost/health"]
      interval: 30s
      timeout: 5s
      retries: 3
```

---

## Security Audit Script

```bash
#!/bin/bash
# audit.sh — run against a container name
CONTAINER=${1:-nginx}

echo "=== Security Audit: $CONTAINER ==="

echo ""
echo "--- User ---"
docker exec $CONTAINER id 2>/dev/null || echo "Could not exec"

echo ""
echo "--- Capabilities ---"
docker inspect $CONTAINER --format '{{.HostConfig.CapDrop}}' 2>/dev/null

echo ""
echo "--- Security Options ---"
docker inspect $CONTAINER --format '{{.HostConfig.SecurityOpt}}' 2>/dev/null

echo ""
echo "--- Read-only ---"
docker inspect $CONTAINER --format 'ReadOnly: {{.HostConfig.ReadonlyRootfs}}'

echo ""
echo "--- Memory Limit ---"
BYTES=$(docker inspect $CONTAINER --format '{{.HostConfig.Memory}}')
echo "$((BYTES / 1048576)) MB"

echo ""
echo "--- Port Bindings ---"
docker inspect $CONTAINER --format '{{json .HostConfig.PortBindings}}' | python3 -m json.tool

echo ""
echo "--- OOM Killed ---"
docker inspect $CONTAINER --format 'OOMKilled: {{.State.OOMKilled}}'
```

---

## Comparison: Before vs After

| Control | Baseline | Hardened |
|---------|---------|---------|
| User | root (0) | non-root (1001) |
| Capabilities | 14 caps | 0-1 caps |
| Filesystem | writable | read-only + tmpfs |
| New privileges | allowed | blocked |
| Memory | unlimited | 128MB |
| CPU | unlimited | 0.5 cores |
| Port binding | 0.0.0.0 | 127.0.0.1 |
| Seccomp | Docker default | custom strict |

---

## Verification Checklist

- [ ] `docker exec ... id` shows uid=1001
- [ ] `echo test > /usr` returns permission denied
- [ ] `docker inspect ... SecurityOpt` shows `no-new-privileges`
- [ ] `docker inspect ... ReadonlyRootfs` is `true`
- [ ] `docker inspect ... Memory` shows 128MB limit
- [ ] `curl http://localhost:8080` still serves content

→ [[LAB_06_CICD_WITH_CACHING]]
