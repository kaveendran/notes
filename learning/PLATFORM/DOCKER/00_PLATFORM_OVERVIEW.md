# Docker — Platform Overview

> Read this before Module 01. It gives you the mental model the rest of the curriculum builds on.

---

## The Problem Docker Solves

Before Docker, deploying software looked like this:

```
Developer's laptop:
  - Python 3.8
  - Library A v1.2
  - Library B v3.0
  - Ubuntu 20.04

Staging server:
  - Python 3.6   ← different version!
  - Library A v1.1  ← different version!
  - CentOS 7        ← different OS!

Production server:
  - Python 3.9   ← different again
  - Library A v1.3
  - Windows Server  ← completely different OS
```

**The result**: "It works on my machine" — one of the most expensive phrases in software engineering. Teams spent days debugging environment differences instead of building features.

The traditional solution — virtual machines — solved the isolation problem but created new ones: each VM needs its own OS (1-2GB overhead), takes minutes to boot, and wastes CPU/RAM running duplicate OS kernels.

Docker's insight: you don't need a full OS per application. You just need **isolation** and **consistent packaging**.

---

## What Docker Actually Is

Docker is three things simultaneously, and confusing them leads to confusion:

### 1. A Packaging Format (Image)
A Docker image is a **standardized, portable package** that contains:
- Your application binary/code
- All runtime dependencies (libraries, interpreter, etc.)
- Configuration and environment defaults
- Metadata (what port to expose, how to start, etc.)

This package runs identically on any machine that has a container runtime. The "works on my machine" problem disappears because your machine IS shipped with the software.

### 2. A Runtime (Container)
A Docker container is a **running instance of an image** — an isolated process on the host machine. It uses Linux kernel features (namespaces + cgroups) to feel like a separate machine without the overhead of a VM.

### 3. A Toolchain (CLI + Daemon)
Docker provides the tools to: build images (`docker build`), distribute them (`docker push/pull`), run them (`docker run`), and compose multi-service applications (`docker compose`).

---

## The Container Ecosystem Map

Docker didn't invent containers — it popularized them by making them usable. The full ecosystem is larger:

```
┌─────────────────────────────────────────────────────────────────┐
│                      YOUR LEVEL (tools you use)                  │
│                                                                   │
│  docker CLI    docker compose    docker buildx    helm           │
│  kubectl       podman            skopeo            crane         │
└────────────────────────────┬────────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                    ORCHESTRATION LAYER                           │
│                                                                   │
│  Docker Swarm         Kubernetes          Nomad                  │
│  (built into Docker)  (industry standard) (HashiCorp)            │
└────────────────────────────┬────────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                    RUNTIME LAYER                                  │
│                                                                   │
│  dockerd (Docker daemon)         containerd                      │
│  podman (daemonless)             cri-o (Kubernetes-native)       │
└────────────────────────────┬────────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                    LOW-LEVEL RUNTIME                              │
│                                                                   │
│  runc (reference OCI runtime)    crun (C, faster)                │
│  kata-containers (VM-based)      gVisor (syscall sandbox)        │
└────────────────────────────┬────────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                    LINUX KERNEL                                   │
│                                                                   │
│  Namespaces (isolation)     cgroups (resource limits)            │
│  OverlayFS (layered FS)     seccomp (syscall filter)             │
│  capabilities (fine-grained root) AppArmor/SELinux (MAC)         │
└─────────────────────────────────────────────────────────────────┘
```

---

## The Open Container Initiative (OCI)

In 2015, Docker and the Linux Foundation created the **Open Container Initiative (OCI)** to standardize the container format so it wouldn't be locked to Docker.

OCI defines two specifications:

| Spec | What It Defines | Why It Matters |
|------|----------------|----------------|
| **Image Spec** | How an image is packaged (layers + manifest + config) | A Docker image also runs on containerd, Podman, Kubernetes |
| **Runtime Spec** | How to start a container (namespaces, mounts, process) | runc, crun, kata all implement the same interface |
| **Distribution Spec** | How images are pushed/pulled from registries | DockerHub, ECR, GHCR, ACR all work the same way |

**Practical consequence**: An image you build with `docker build` runs on Kubernetes (via containerd) without modification. The format is universal.

---

## Docker's Full Product Suite

Docker Inc. (the company) makes several products. Understanding what each one is prevents confusion:

| Product | What It Is | Who Uses It |
|---------|-----------|------------|
| **Docker Engine** | The core Linux daemon (`dockerd`) + CLI | Servers, CI machines |
| **Docker Desktop** | GUI app for Mac/Windows + VM that runs Docker Engine | Developers on non-Linux |
| **Docker Hub** | Public image registry (hub.docker.com) | Everyone — hosts `nginx`, `python`, etc. |
| **Docker Compose** | Multi-container app definition tool | Developers, CI |
| **Docker Swarm** | Built-in container orchestration | Small-scale production |
| **Docker Build Cloud** | Cloud-hosted multi-platform builders | Teams needing fast CI builds |
| **Docker Scout** | Security scanning + recommendations | DevSecOps |

**What's open source vs commercial**: Docker Engine, Docker CLI, BuildKit, and Compose are open source (Apache 2.0). Docker Desktop requires a paid subscription for companies > 250 employees.

---

## The containerd Story

This is the piece most developers don't know but should:

In 2017, Docker **donated its core runtime to the CNCF** as `containerd`. This means:

```
Before 2017:
  docker CLI → dockerd → (everything inside one daemon)

After (current):
  docker CLI → dockerd → containerd → runc → container
                  ↑
         dockerd is now a thin layer
         containerd is the real engine
```

**Why this matters to you**:
- Kubernetes dropped Docker as a runtime in 2020 and now uses containerd directly
- containerd is on every Kubernetes node
- If you understand Docker, you understand Kubernetes's runtime layer
- Images built with Docker run on Kubernetes without changes (same OCI format)

---

## Docker vs Kubernetes — The Relationship

This confuses almost everyone starting out.

```
Docker:        Runs containers on ONE machine
               "Start this container on this server"

Kubernetes:    Orchestrates containers across MANY machines
               "Keep 10 copies of this container running,
                restart failed ones, balance traffic,
                manage config and secrets"
```

They're not alternatives — they work together:

```
Your code
    ↓
Docker (builds the image + tests it locally)
    ↓
Registry (stores the image)
    ↓
Kubernetes (pulls the image and runs it across a cluster)
    ↓
containerd (the runtime inside each Kubernetes node)
    ↓
runc (actually starts the container)
```

Learning order: **Docker first, then Kubernetes**. Kubernetes is built on the same container concepts — if you don't understand images, layers, health checks, resource limits, and networking in Docker, Kubernetes will feel like black magic.

---

## Docker in the Cloud

Every major cloud provider has native container services built on top of Docker/OCI:

| Cloud | Managed Registry | Managed Container Service | Notes |
|-------|-----------------|--------------------------|-------|
| AWS | ECR (Elastic Container Registry) | ECS (Fargate), EKS | ECR is OCI-compatible |
| GCP | Artifact Registry | Cloud Run, GKE | Cloud Run = serverless containers |
| Azure | ACR (Container Registry) | ACI, AKS | |
| DigitalOcean | DOCR | App Platform, DOKS | |

**Cloud Run / Fargate** = "just run my container, I don't want to manage servers." You push a Docker image, they handle the VM, scaling, and routing. This is why Docker skills are directly cloud skills.

---

## The Build Ecosystem

Building images is more complex than one tool:

| Tool | What It Does | When to Use |
|------|-------------|------------|
| **docker build** | Standard build (uses BuildKit) | Most cases |
| **docker buildx** | Extended build: multi-platform, remote builders | Multi-arch images |
| **BuildKit** | The build engine inside Docker | Always (it's the default) |
| **Kaniko** | Build images without Docker daemon (no root) | Kubernetes-based CI |
| **Buildah** | Build OCI images without daemon (RedHat ecosystem) | RHEL/OpenShift CI |
| **ko** | Build Go binaries directly into OCI images | Go-specific, zero Dockerfile |
| **jib** | Build Java images without Dockerfile | Java/Maven/Gradle projects |

---

## The Security Ecosystem

Security around containers has its own toolchain:

| Tool | What It Does |
|------|-------------|
| **Trivy** | Scan images for OS + language dependency CVEs |
| **Snyk** | Similar to Trivy, commercial options |
| **Grype** | CVE scanner (Anchore) |
| **Syft** | Generate SBOMs from images |
| **Cosign** | Sign and verify images (Sigstore) |
| **Notary v2** | Image signing (older standard) |
| **Falco** | Runtime security — detects anomalous container behavior |
| **OPA/Gatekeeper** | Policy enforcement for Kubernetes (admits/rejects images) |
| **AppArmor / seccomp** | Kernel-level syscall filtering (built into Linux) |

---

## The Observability Ecosystem

Monitoring containers in production:

| Tool | What It Does |
|------|-------------|
| **cAdvisor** | Container-level CPU, memory, network, disk metrics |
| **Prometheus** | Metrics collection + storage + alerting |
| **Grafana** | Metrics visualization + dashboards |
| **Loki** | Log aggregation (like Prometheus but for logs) |
| **Jaeger / Zipkin** | Distributed tracing |
| **Fluent Bit** | Lightweight log forwarder (containers → Elasticsearch/Loki/S3) |
| **Fluentd** | Heavier log aggregator |
| **OpenTelemetry** | Unified observability standard (metrics + traces + logs) |

---

## How Docker Fits into a Modern Engineering Org

```
Developer Workflow:
  code → docker compose up (local dev)
       → docker build (test image)
       → git push

CI/CD Pipeline (automated):
  git push → build image → run tests in containers
           → scan for CVEs → sign image
           → push to registry → deploy

Production:
  Kubernetes pulls image from registry
  containerd runs it
  Prometheus + Grafana monitors it
  Falco watches for anomalies
  Loki/Grafana surfaces logs
```

Docker is the entry point to all of this. The image you build with `docker build` is the artifact that flows through the entire pipeline.

---

## The Linux Kernel Foundation

Everything in Docker ultimately depends on three Linux kernel features. You don't need to implement them, but understanding them prevents cargo-culting:

### Namespaces — Isolation
Think of namespaces as a "private view" of system resources. A container has its own namespace for:
- **Processes**: the container thinks it's the only thing running (its PID 1 is actually PID 47382 on the host)
- **Network**: its own network interfaces, routing table, firewall rules
- **Filesystem**: its own filesystem root (chroot on steroids)
- **Users**: its root (uid 0) maps to an unprivileged user on the host (if user namespaces enabled)
- **Hostname**: its own hostname, not the host's

No kernel patch, no hypervisor — just the existing Linux namespace API.

### cgroups — Resource Control
Control Groups limit what a process **is allowed to use**. Without them, one container can consume all RAM and crash every other container. With cgroups, each container gets a hard limit. The kernel enforces it, not userspace.

### OverlayFS — Layered Filesystem
Images are stacked read-only layers. Containers get a thin writable layer on top. This means:
- The 100MB `python:3.12-slim` base layer is shared across all containers using it — stored once, used many times
- Building a new image only needs to store what changed
- Pulling an image only downloads layers not already present

---

## Common Misconceptions Cleared Up

| Misconception | Reality |
|--------------|---------|
| "Containers are lightweight VMs" | No — they're isolated processes sharing the host kernel. VMs have a full separate kernel. |
| "Docker = containers" | Docker is one implementation. Podman, containerd, CRI-O are alternatives. |
| "Containers are secure by default" | No — a root container on a default setup has significant attack surface. Security is layered. |
| "Docker is needed on Kubernetes" | No — Kubernetes uses containerd directly. Docker is for building + local dev. |
| "`latest` tag is stable" | No — `latest` is just a conventional tag that changes whenever the maintainer pushes. |
| "More layers = bigger image" | Not quite — total layer size matters, not count. Combining layers that clean up in the same RUN reduces size. |
| "Containers are stateless" | By default, yes. But you can attach persistent volumes — databases commonly run in containers. |

---

## Why Learn This in 2025+

Container skills are now baseline infrastructure literacy — not optional for backend/platform/DevOps engineers.

**Where containers are used**:
- Every major cloud provider's compute platform (ECS, Cloud Run, App Service, Lambda containers)
- Every Kubernetes deployment (which is now most production workloads)
- CI/CD pipelines — tests run in containers for reproducibility
- Local development environments (Compose replaces "install everything on your laptop")
- Serverless (AWS Lambda supports container images)
- Machine learning (every ML training job is containerized for reproducibility)

**Roles that need this**:
- Backend engineers (deploy their own services)
- DevOps / Platform engineers (build the container infrastructure)
- ML engineers (reproducible training environments)
- Data engineers (Airflow, Spark, pipelines all containerized)
- Security engineers (vulnerability scanning, runtime security)
- Frontend engineers (build pipelines, dev environments)

---

## Reading Map: What Each Module Builds

```
Module 01  — WHY containers exist at the kernel level
Module 02  — HOW to use the Docker toolchain day-to-day
Module 03  — HOW images are stored and shared efficiently
Module 04  — HOW containers start, stop, and die
Module 05  — HOW data persists beyond container lifetime
Module 06  — HOW containers talk to each other and the world
──────────────── You can now USE Docker ────────────────
Module 07  — HOW to write Dockerfiles that build correctly
Module 08  — HOW to make images small and fast to build
Module 09  — HOW to distribute images through registries
Module 10  — HOW to define and run multi-service apps
Module 11  — HOW to handle complex Compose configurations
Module 12  — HOW to make Docker work in your dev workflow
──────────────── You can now BUILD with Docker ──────────
Module 13  — HOW to restrict what containers can do
Module 14  — HOW to detect and sign images for integrity
Module 15  — HOW to handle secrets without leaking them
Module 16  — HOW to prevent containers from starving each other
Module 17  — HOW to collect and route container output
Module 18  — HOW to detect and react to container failures
──────────────── You can now OPERATE Docker in production ──
Module 19  — HOW to build for arm64 + amd64 from one Dockerfile
Module 20  — HOW to use BuildKit's advanced features for speed
Module 21  — HOW to wire Docker into a real CI/CD pipeline
Module 22  — HOW Docker works at the binary level, and how to debug deep
──────────────── You are now a Docker master ────────────────
```

---

## Start Here

→ [[00_CURRICULUM]] — Full module and lab index
→ [[01_WHAT_IS_DOCKER]] — Begin Module 01: namespaces, cgroups, what Docker actually is
