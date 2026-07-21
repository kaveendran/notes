# 03 — Images and Layers

## Theory

### What Is a Docker Image?
An image is an **ordered stack of read-only layers** plus a JSON config file. It is not a monolithic file — it's a manifest pointing to individual layer tarballs.

```
Image: python:3.12-slim
  ├── config.json          (env vars, entrypoint, labels, exposed ports)
  └── layers/
      ├── sha256:a3f...    (debian base: /bin, /lib, /usr, etc)
      ├── sha256:b7c...    (Python interpreter + stdlib)
      └── sha256:c91...    (pip, setuptools)
```

### Content-Addressable Storage
Every layer is identified by its SHA256 hash of its content. This means:
- Two images sharing the same base layer share the same bytes on disk
- You can verify integrity — if the hash matches, the content is identical
- Pulling an image only downloads layers you don't already have

```bash
docker inspect python:3.12-slim --format '{{json .RootFS.Layers}}'
# ["sha256:abc...", "sha256:def...", ...]

# Where layers live on disk (overlay2):
ls /var/lib/docker/overlay2/
```

### How overlay2 Works
Docker's default storage driver is **overlay2**, which uses Linux's OverlayFS:

```
Container view (merged):
  +-----------+
  | upperdir  |  ← writable layer (container-specific, ephemeral)
  +-----------+
  | layer N   |  ← read-only (your app)
  | layer N-1 |  ← read-only (deps)
  | layer 1   |  ← read-only (base OS)
  +-----------+
      ↓ presented as single unified filesystem at "merged"
```

- **lowerdir**: the read-only image layers
- **upperdir**: the container's writable layer
- **workdir**: internal OverlayFS bookkeeping
- **merged**: the unified view the container sees

Copy-on-Write (CoW): when a container modifies a file from a lower layer, OverlayFS **copies** it to upperdir first, then modifies. The original lower layer is untouched.

### Image Manifest and Registry Protocol
When you pull an image, Docker:
1. Fetches the **manifest** (JSON listing all layer digests)
2. Checks which layers are missing locally
3. Pulls only missing layers (compressed tar)
4. Decompresses and stores in `/var/lib/docker/overlay2/`

Multi-architecture images use a **manifest list** (fat manifest) that points to per-arch manifests.

### Image Tags vs Digests
- **Tag** (`nginx:1.25`): mutable pointer, can be reassigned. `nginx:latest` changes over time.
- **Digest** (`nginx@sha256:abc...`): immutable, cryptographic reference. Use in production.

```bash
# Pull by digest (guaranteed immutable)
docker pull nginx@sha256:a3ea269...

# See digest of a local image
docker inspect nginx --format '{{.RepoDigests}}'
```

### Understanding `docker history`
```bash
docker history python:3.12-slim
# Shows each layer, its size, and the command that created it
# <missing> for layers from the base image (expected)
```

---

## Key Commands Reference

| Command | Purpose |
|---------|---------|
| `docker images` | List local images |
| `docker inspect IMAGE` | Full image metadata |
| `docker history IMAGE` | Show layers and commands |
| `docker pull IMAGE` | Pull from registry |
| `docker rmi IMAGE` | Remove image |
| `docker tag SRC DST` | Create new tag |
| `docker save IMAGE > file.tar` | Export image |
| `docker load < file.tar` | Import image |
| `docker image prune` | Remove dangling images |
| `docker image prune -a` | Remove all unused images |

---

## Lab Exercises

**Exercise 1**: Inspect layers of a real image.
```bash
docker pull python:3.12-slim
docker history python:3.12-slim
docker inspect python:3.12-slim | python3 -m json.tool | grep -A5 RootFS
```

**Exercise 2**: See layer sharing in action.
```bash
docker pull ubuntu:22.04
docker pull ubuntu:20.04
docker images   # both ubuntu versions share some base layers
docker system df   # total size much less than sum of individual images
```

**Exercise 3**: Use tags and digests.
```bash
docker pull nginx:latest
docker inspect nginx:latest --format '{{.RepoDigests}}'
# Note the sha256 digest — use it to pin
docker pull nginx@sha256:<digest-from-above>
```

**Exercise 4**: See overlay2 filesystem structure.
```bash
docker run -d --name overlay-test nginx
docker inspect overlay-test --format '{{.GraphDriver.Data}}'
# Shows UpperDir, LowerDir, MergedDir, WorkDir

# Look at the upperdir (writable layer) — empty until you write something
ls $(docker inspect overlay-test --format '{{.GraphDriver.Data.UpperDir}}')

# Write something inside the container
docker exec overlay-test sh -c "echo hello > /tmp/test.txt"

# Now check upperdir on host — file appears there
ls $(docker inspect overlay-test --format '{{.GraphDriver.Data.UpperDir}}')
docker rm -f overlay-test
```

---

## Gotchas / Traps
- **Tags are not immutable.** `FROM node:18` in a Dockerfile can produce different images on different days. Pin with digest in production Dockerfiles.
- Deleting a tag (`docker rmi nginx:latest`) only removes the tag, not the layers, if other tags reference the same image.
- **Dangling images** (`<none>:<none>`) are layers that no longer have a tag — often left by rebuilds. Clean with `docker image prune`.
- CoW has overhead: containers that heavily modify many base image files (like APT updates inside a running container) create large upper layers. Do it in the Dockerfile instead.
- overlay2 requires a kernel ≥ 4.0 and the `overlay` module loaded. On older systems you might get devicemapper (deprecated, avoid).

## Next

→ [[04_CONTAINERS_LIFECYCLE]] — Container lifecycle, signals, restart policies, exec patterns
