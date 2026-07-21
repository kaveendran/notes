# 13 — Container Security

## Theory

### The Threat Model
Containers are NOT a security boundary the way VMs are. If a container process:
- Escapes its namespaces (container breakout)
- Runs as root inside and mounts the host filesystem
- Has capabilities that allow kernel exploits

...then the host is compromised. Defense-in-depth: multiple layers of restriction.

### Layer 1: Run as Non-Root

The most impactful single change. By default, containers run as root (uid 0) inside the container. Root inside ≈ root on host for most practical attack scenarios.

```dockerfile
# In Dockerfile
RUN addgroup --system --gid 1001 appgroup \
    && adduser --system --uid 1001 --gid 1001 --no-create-home appuser

# Change ownership of app files to appuser
COPY --chown=appuser:appgroup . /app

USER 1001:1001    # switch to non-root before CMD/ENTRYPOINT
```

```bash
# At runtime
docker run --user 1000:1000 myapp

# Verify: app cannot write to system directories
docker run --user 1000 alpine touch /etc/hosts   # should fail
```

### Layer 2: Linux Capabilities

Root isn't binary — it's a set of **capabilities**. Docker grants a default set to containers. You can drop capabilities you don't need (principle of least privilege).

Default capabilities Docker grants:
```
AUDIT_WRITE, CHOWN, DAC_OVERRIDE, FOWNER, FSETID, KILL, MKNOD,
NET_BIND_SERVICE, NET_RAW, SETFCAP, SETGID, SETPCAP, SETUID, SYS_CHROOT
```

```bash
# Drop all capabilities, add back only what's needed
docker run --cap-drop ALL --cap-add NET_BIND_SERVICE nginx

# Drop specific dangerous ones
docker run --cap-drop SYS_ADMIN --cap-drop NET_RAW myapp

# See what capabilities a process has
docker run --rm alpine sh -c "cat /proc/1/status | grep Cap"
# CapPrm, CapEff, CapBnd lines — decode with capsh
capsh --decode=00000000a80425fb
```

Dangerous capabilities to always drop:
| Capability | Why Dangerous |
|-----------|---------------|
| `SYS_ADMIN` | ~50 syscalls, container escape risk |
| `NET_ADMIN` | Can reconfigure host networking |
| `SYS_PTRACE` | Can read memory of any process |
| `SYS_MODULE` | Load kernel modules |
| `NET_RAW` | Raw packets, ARP spoofing |

### Layer 3: Seccomp Profiles

Seccomp (Secure Computing Mode) filters which **system calls** a process can make. Docker ships a default seccomp profile that blocks ~44 dangerous syscalls.

```bash
# Check if default seccomp is active
docker info | grep Seccomp

# Run without any seccomp (dangerous, for debugging only)
docker run --security-opt seccomp=unconfined myapp

# Custom seccomp profile
docker run --security-opt seccomp=/path/to/profile.json myapp
```

Custom seccomp profile structure:
```json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "syscalls": [
    {
      "names": ["read", "write", "open", "close", "stat", "fstat",
                "mmap", "mprotect", "munmap", "brk", "exit_group"],
      "action": "SCMP_ACT_ALLOW"
    }
  ]
}
```

Start with `docker/default` and remove what you don't need.

### Layer 4: AppArmor

AppArmor (and SELinux on RHEL-based) enforce Mandatory Access Control (MAC) at the kernel level — policies about what files/capabilities processes can access.

```bash
# Docker applies docker-default AppArmor profile by default
docker inspect CONTAINER | grep -i apparmor

# Custom AppArmor profile
docker run --security-opt apparmor=my-profile myapp

# Disable AppArmor (dangerous)
docker run --security-opt apparmor=unconfined myapp
```

### Layer 5: Read-Only Filesystem

Prevent the container from modifying its own filesystem (no writes outside of explicit tmpfs/volume mounts):

```bash
docker run --read-only myapp

# Most apps need some writable areas — add tmpfs for those
docker run --read-only \
  --tmpfs /tmp \
  --tmpfs /run \
  --tmpfs /var/cache \
  myapp
```

In Compose:
```yaml
services:
  web:
    image: myapp
    read_only: true
    tmpfs:
      - /tmp
      - /run
```

### Layer 6: No New Privileges

Prevents the container from gaining privileges through setuid binaries:

```bash
docker run --security-opt no-new-privileges myapp
```

This means even if the container has a setuid binary, it cannot escalate to root. Always set this.

### Layer 7: User Namespaces (Rootless Docker)

The ultimate: run Docker itself as a non-root user. Container's root (uid 0) maps to an unprivileged user on the host.

```bash
# Check if user namespace remapping is configured
docker info | grep Userns

# Enable in /etc/docker/daemon.json:
{
  "userns-remap": "default"   # creates dockremap user
}

# Or run rootless Docker (different installation)
dockerd-rootless-setuptool.sh install
```

With user namespace remapping:
- Container uid 0 = host uid 100000+ (unprivileged)
- Container escape to "root" only gets you a normal user on host

### Putting It Together: Hardened Container

```bash
docker run \
  --user 1000:1000 \
  --cap-drop ALL \
  --cap-add NET_BIND_SERVICE \
  --security-opt no-new-privileges \
  --security-opt seccomp=/etc/docker/seccomp-strict.json \
  --read-only \
  --tmpfs /tmp:size=64m \
  --memory=256m \
  --cpus=0.5 \
  myapp
```

### Privileged Mode (Anti-Pattern)

```bash
docker run --privileged myapp
```

`--privileged` gives the container **all capabilities** and disables seccomp, AppArmor, and device isolation. Equivalent to running as root on the host. Never use in production. Only for legitimate use cases like running Docker-in-Docker in CI.

---

## Security Checklist

| Control | Command/Config | Priority |
|---------|---------------|---------|
| Non-root user | `USER 1001` in Dockerfile | Critical |
| Drop all caps | `--cap-drop ALL` | High |
| No new privileges | `--security-opt no-new-privileges` | High |
| Read-only rootfs | `--read-only` | High |
| Resource limits | `--memory --cpus` | High |
| Seccomp profile | default (auto) or custom | Medium |
| AppArmor | default (auto) | Medium |
| User namespaces | daemon config | High |
| Avoid privileged | never `--privileged` | Critical |

---

## Lab Exercises

**Exercise 1**: Non-root user enforcement.
```bash
# Default: root inside container
docker run --rm alpine id   # uid=0(root)

# Force non-root
docker run --rm --user 1000:1000 alpine id   # uid=1000

# Test write restriction
docker run --rm --user 1000:1000 alpine sh -c "echo test > /etc/hosts"
# Permission denied — cannot write to system files as non-root
```

**Exercise 2**: Drop capabilities.
```bash
# Default — can bind to port <1024 (NET_BIND_SERVICE)
docker run --rm alpine sh -c "nc -l -p 80 &; echo OK"

# Drop NET_BIND_SERVICE
docker run --rm --cap-drop NET_BIND_SERVICE alpine sh -c "nc -l -p 80 || echo BLOCKED"
```

**Exercise 3**: Read-only container.
```bash
docker run --rm --read-only alpine sh -c "echo test > /tmp/test" 2>&1   # fails

docker run --rm --read-only --tmpfs /tmp alpine sh -c "echo test > /tmp/test && cat /tmp/test"
# Success: /tmp is writable (tmpfs), rest is read-only
```

**Exercise 4**: Inspect security settings on a running container.
```bash
docker run -d --name sec-test \
  --user 1000 \
  --cap-drop ALL \
  --read-only \
  --tmpfs /tmp \
  alpine sleep 1000

docker inspect sec-test | python3 -m json.tool | grep -A5 -E '"CapDrop|ReadonlyRootfs|SecurityOpt'
docker rm -f sec-test
```

---

## Gotchas / Traps
- `--user` only works if the UID exists in the container or the app doesn't require named users. Some apps call `getpwuid()` and crash if the UID has no `/etc/passwd` entry. Fix: add an entry to `/etc/passwd` in the Dockerfile or use `--user` with a user that exists in the image.
- `--read-only` breaks many apps that write to their install directories at runtime. Test thoroughly — and use `--tmpfs` for the directories they need to write to.
- `--cap-drop ALL` removes `SETUID` and `SETGID`, which some apps need for privilege separation. Test each capability drop.
- Docker's **default seccomp profile** blocks many syscalls already. Custom profiles should start from the Docker default, not from scratch.
- `--privileged` is sometimes used in CI for Docker-in-Docker (DinD). It's a real security risk — see module 21 for better alternatives (socket mount or Kaniko).

## Next

→ [[14_IMAGE_SECURITY]] — Scanning, signing, SBOM, supply chain
