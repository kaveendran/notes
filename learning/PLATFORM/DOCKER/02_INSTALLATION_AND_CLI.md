# 02 — Installation and CLI

## Theory

### Install Docker Engine (Linux)
```bash
# Ubuntu/Debian — official method
curl -fsSL https://get.docker.com | sh

# Or step-by-step
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Add your user to docker group (avoid sudo on every command)
sudo usermod -aG docker $USER
newgrp docker   # apply without logout
```

### The Daemon Configuration File
`/etc/docker/daemon.json` controls dockerd behavior:

```json
{
  "data-root": "/var/lib/docker",
  "storage-driver": "overlay2",
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "dns": ["8.8.8.8", "1.1.1.1"],
  "insecure-registries": [],
  "registry-mirrors": [],
  "live-restore": true,
  "default-ulimits": {
    "nofile": { "Name": "nofile", "Hard": 64000, "Soft": 64000 }
  }
}
```

Important flags:
- `live-restore: true` — containers keep running if dockerd restarts (production must-have)
- `data-root` — change where Docker stores images/containers (useful if `/var` is small)
- `log-driver` — global default log driver for all containers

```bash
# Reload daemon config
sudo systemctl reload docker
# Or restart (containers stop if live-restore is false)
sudo systemctl restart docker
```

### CLI Anatomy

```
docker [management-command] [subcommand] [options] [arguments]

Management commands:
  container    Manage containers
  image        Manage images
  volume       Manage volumes
  network      Manage networks
  system       System-wide commands
  compose      Docker Compose (plugin)
  buildx       Extended build capabilities
  context      Manage contexts (remote daemons)

Common shorthand (legacy style still works):
  docker run   = docker container run
  docker ps    = docker container ls
  docker rm    = docker container rm
  docker rmi   = docker image rm
```

### The Most Used Commands

```bash
# --- Container lifecycle ---
docker run [OPTIONS] IMAGE [CMD]          # create + start
docker start CONTAINER                    # start a stopped container
docker stop CONTAINER                     # graceful (SIGTERM → SIGKILL)
docker kill CONTAINER                     # immediate SIGKILL
docker restart CONTAINER                  # stop + start
docker rm CONTAINER                       # remove stopped container
docker rm -f CONTAINER                    # remove running container (force)

# --- Container state ---
docker ps                                 # running containers
docker ps -a                              # all containers
docker ps -q                              # only IDs (useful for scripting)
docker inspect CONTAINER                  # full JSON metadata
docker logs CONTAINER                     # stdout/stderr
docker logs -f CONTAINER                  # follow (tail -f)
docker logs --tail 50 CONTAINER           # last 50 lines
docker stats                              # live CPU/mem/net/disk stats
docker top CONTAINER                      # processes inside container

# --- Interact with containers ---
docker exec -it CONTAINER bash            # open shell
docker exec CONTAINER ls /app             # run command non-interactively
docker cp CONTAINER:/app/file.txt .       # copy file out of container
docker cp ./file.txt CONTAINER:/app/      # copy file into container

# --- Images ---
docker images                             # list local images
docker pull IMAGE[:TAG]                   # pull from registry
docker push IMAGE[:TAG]                   # push to registry
docker rmi IMAGE                          # remove image
docker tag SOURCE_IMAGE TARGET_IMAGE      # create alias tag
docker history IMAGE                      # show layers
docker save IMAGE | gzip > image.tar.gz  # export image to file
docker load < image.tar.gz               # import image from file

# --- Build ---
docker build -t myapp:latest .            # build from ./Dockerfile
docker build -f other.Dockerfile .        # use a different Dockerfile
docker build --no-cache .                 # disable build cache

# --- System ---
docker info                               # daemon info, storage driver, etc
docker version                            # client + server version
docker system df                          # disk usage breakdown
docker system prune                       # remove all unused data
docker system prune -a                    # also remove unused images
docker system events                      # live event stream from daemon
```

### Docker Contexts (Remote Daemons)

Contexts let you switch between Docker daemons without changing config:

```bash
docker context ls                          # list contexts
docker context create remote-prod \
  --docker "host=ssh://user@prod-server"  # create SSH context
docker context use remote-prod             # switch to remote
docker ps                                  # now runs against remote daemon
docker context use default                 # switch back
```

### Important `docker run` Flags

```bash
docker run \
  -d                          # detach (run in background)
  -it                         # interactive terminal
  --rm                        # auto-remove when container exits
  --name mycontainer          # assign name
  -p 8080:80                  # port map: host:container
  -p 127.0.0.1:8080:80        # bind to specific host interface
  -v myvolume:/app/data       # named volume
  -v $(pwd)/src:/app/src      # bind mount
  -e MY_VAR=value             # set environment variable
  --env-file .env             # load env from file
  --network mynet             # connect to network
  --memory=512m               # memory limit
  --cpus=1.5                  # CPU limit
  --restart=always            # restart policy
  --user 1000:1000            # run as specific uid:gid
  --read-only                 # read-only rootfs
  --entrypoint /bin/sh        # override entrypoint
  IMAGE CMD                   # override CMD
```

---

## Key Commands Reference

| Command | Purpose |
|---------|---------|
| `docker ps -a` | All containers (including stopped) |
| `docker inspect` | Full JSON metadata for any object |
| `docker logs -f` | Follow container stdout/stderr |
| `docker exec -it ... bash` | Shell into running container |
| `docker system df` | See what's consuming disk |
| `docker system prune -a` | Full cleanup of unused resources |
| `docker context use` | Switch to a different Docker daemon |

---

## Lab Exercises

**Exercise 1**: Run your first container and explore it.
```bash
docker run -it --rm ubuntu bash
# Inside container:
hostname
ps aux              # notice: only bash and ps running
cat /etc/os-release
exit
```

**Exercise 2**: Run nginx and map a port.
```bash
docker run -d --name web -p 8080:80 nginx
curl http://localhost:8080
docker logs web
docker stats web --no-stream
docker stop web
docker rm web
```

**Exercise 3**: Use exec to investigate a running container.
```bash
docker run -d --name debug-me nginx
docker exec -it debug-me bash
  # inside: apt-get install -y procps && ps aux
  # inside: cat /etc/nginx/nginx.conf
  # inside: exit
docker rm -f debug-me
```

**Exercise 4**: Use contexts to understand the concept.
```bash
docker context ls
docker context inspect default
# (If you have a remote server, create an SSH context and test it)
```

**Exercise 5**: System housekeeping.
```bash
docker system df
docker run --rm busybox echo "temp"   # creates and removes immediately
docker system prune --filter "until=1h"   # remove resources older than 1h
```

---

## Gotchas / Traps
- `docker run` without `-d` attaches your terminal. Ctrl+C kills the container, not just detaches. Use Ctrl+P, Ctrl+Q to detach.
- `-p 8080:80` binds to `0.0.0.0:8080` (all interfaces) by default. In production, bind to `127.0.0.1:8080` to avoid exposing to the network.
- `docker rm` only removes stopped containers. `docker rm -f` removes running containers — use carefully.
- `docker system prune -a` removes ALL unused images, including images you might want. Check `docker system df` first.
- `live-restore: true` in daemon.json is critical in production. Without it, restarting dockerd stops all containers.
- Containers inherit the host's DNS by default. If your app can't resolve hostnames, check the container's `/etc/resolv.conf`.

## Next

→ [[03_IMAGES_AND_LAYERS]] — How images are built, stored, and shared
