# Docker: Ruthless Mastery Curriculum

> **Goal**: Complete mastery of Docker — from container internals to production-grade builds, security, and CI/CD.
> **Structure**: Each module = concept → commands → real exercises → gotchas. Each lab = a real system you build end-to-end.
> **New here?** Read [[00_PLATFORM_OVERVIEW]] first — it maps the entire Docker/container ecosystem and explains why each module exists.

---

## Modules

| # | Module | Focus |
|---|--------|-------|
| 01 | [[01_WHAT_IS_DOCKER]] | Namespaces, cgroups, OCI spec — what Docker actually is |
| 02 | [[02_INSTALLATION_AND_CLI]] | Install, daemon config, CLI anatomy, contexts |
| 03 | [[03_IMAGES_AND_LAYERS]] | Image layers, UnionFS, content-addressable storage |
| 04 | [[04_CONTAINERS_LIFECYCLE]] | Run, exec, stop, kill, signals, restart policies |
| 05 | [[05_VOLUMES_AND_STORAGE]] | Named volumes, bind mounts, tmpfs, storage drivers |
| 06 | [[06_NETWORKING]] | Bridge, host, overlay, macvlan — and embedded DNS |
| 07 | [[07_DOCKERFILE_DEEP_DIVE]] | All instructions, build context, .dockerignore, ARG vs ENV |
| 08 | [[08_IMAGE_OPTIMIZATION]] | Multi-stage builds, layer caching, distroless, scratch |
| 09 | [[09_REGISTRY]] | Push/pull, DockerHub, private registry, tags, digests |
| 10 | [[10_DOCKER_COMPOSE]] | Services, networks, volumes, depends_on, env files |
| 11 | [[11_COMPOSE_ADVANCED]] | Healthchecks, profiles, override files, extends, secrets |
| 12 | [[12_DEVELOPMENT_WORKFLOWS]] | Watch mode, Compose for dev, live reload, Compose for CI |
| 13 | [[13_CONTAINER_SECURITY]] | Capabilities, seccomp, AppArmor, read-only rootfs, user NS |
| 14 | [[14_IMAGE_SECURITY]] | Scanning (trivy), signing (cosign), SBOM, supply chain |
| 15 | [[15_SECRETS_MANAGEMENT]] | Docker secrets, env vs secrets, patterns at scale |
| 16 | [[16_RESOURCE_CONSTRAINTS]] | CPU, memory, OOM killer, cgroups v2, resource limits |
| 17 | [[17_LOGGING]] | Log drivers, structured logging, log rotation, aggregation |
| 18 | [[18_HEALTH_CHECKS]] | HEALTHCHECK instruction, restart policies, dependency chains |
| 19 | [[19_MULTI_PLATFORM_BUILDS]] | buildx, QEMU, cross-compile, multi-arch manifests |
| 20 | [[20_BUILDKIT_ADVANCED]] | Cache mounts, secret mounts, SSH mounts, attestations |
| 21 | [[21_DOCKER_IN_CICD]] | GitHub Actions, layer caching in CI, DinD vs socket |
| 22 | [[22_INTERNALS_AND_DEBUGGING]] | containerd, runc, OCI spec, nsenter, debugging at depth |

---

## Labs

| # | Lab | What You Build |
|---|-----|----------------|
| LAB 01 | [[LABS/LAB_01_CONTAINERIZE_PYTHON_APP]] | Containerize a FastAPI app from scratch |
| LAB 02 | [[LABS/LAB_02_MULTISTAGE_GO_BUILD]] | Multi-stage build: Go → 8 MB production image |
| LAB 03 | [[LABS/LAB_03_FULL_STACK_COMPOSE]] | Web + Postgres + Redis with Compose + health checks |
| LAB 04 | [[LABS/LAB_04_PRIVATE_REGISTRY_AND_SIGNING]] | Local registry + cosign image signing pipeline |
| LAB 05 | [[LABS/LAB_05_SECURITY_HARDENING]] | Harden a container: drop caps, seccomp, read-only rootfs |
| LAB 06 | [[LABS/LAB_06_CICD_WITH_CACHING]] | GitHub Actions pipeline with registry cache |
| LAB 07 | [[LABS/LAB_07_MULTI_PLATFORM_BUILD]] | Build and push arm64 + amd64 manifest |
| LAB 08 | [[LABS/LAB_08_PRODUCTION_MONITORING]] | Prometheus + Grafana + cAdvisor container stack |
| LAB 09 | [[LABS/LAB_09_DEBUGGING_CONTAINERS]] | Diagnose and fix 6 broken container scenarios |
| LAB 10 | [[LABS/LAB_10_CAPSTONE_MICROSERVICES]] | Full microservices stack: 4 services, secrets, network isolation |

---

## Learning Path

```
Beginner → Modules 01–06      (what Docker is + daily usage)
Builder  → Modules 07–12      (building real images + compose)
Operator → Modules 13–18      (security, logging, constraints)
Advanced → Modules 19–22      (multi-arch, BuildKit, CI, internals)
Master   → All 10 Labs        (build everything end-to-end)
```

---

## How to use this curriculum
1. Read every module's theory section without running anything — build the mental model first.
2. Run every command block in a real terminal. No skipping.
3. Complete the in-module exercises before moving to the next module.
4. After each phase, do the corresponding labs — they reinforce the phase.
5. Return to the Gotchas section after you think you know a topic.
