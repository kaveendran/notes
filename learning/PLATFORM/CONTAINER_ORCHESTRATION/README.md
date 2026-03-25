# Container Orchestration Mastery

## What You Will Master
- **Docker Swarm** — native Docker clustering, production-grade service orchestration
- **Kubernetes** — the industry-standard orchestration platform used at every scale

## Learning Path

```
Phase 1 → Docker Swarm (2–3 weeks)
Phase 2 → Kubernetes Core (4–6 weeks)
Phase 3 → Kubernetes Advanced (3–4 weeks)
Phase 4 → Production Patterns (2–3 weeks)
```

---

## Docker Swarm Curriculum

| # | Topic | File |
|---|-------|------|
| 01 | Introduction & Core Concepts | `DOCKER_SWARM/01_INTRO.md` |
| 02 | Setup & Cluster Initialization | `DOCKER_SWARM/02_SETUP.md` |
| 03 | Services & Replicas | `DOCKER_SWARM/03_SERVICES.md` |
| 04 | Overlay Networking | `DOCKER_SWARM/04_NETWORKING.md` |
| 05 | Volumes & Storage | `DOCKER_SWARM/05_STORAGE.md` |
| 06 | Secrets & Configs | `DOCKER_SWARM/06_SECRETS.md` |
| 07 | Stacks & Compose | `DOCKER_SWARM/07_STACKS.md` |
| 08 | Monitoring & Logging | `DOCKER_SWARM/08_MONITORING.md` |

### Practicals
| # | Lab | File |
|---|-----|------|
| P01 | First Swarm Cluster | `DOCKER_SWARM/PRACTICALS/P01_first_swarm.md` |
| P02 | Scaling Services | `DOCKER_SWARM/PRACTICALS/P02_scaling_services.md` |
| P03 | Rolling Updates & Rollbacks | `DOCKER_SWARM/PRACTICALS/P03_rolling_updates.md` |
| P04 | Overlay Networking Lab | `DOCKER_SWARM/PRACTICALS/P04_overlay_networking.md` |
| P05 | Secrets & Configs Lab | `DOCKER_SWARM/PRACTICALS/P05_secrets_configs.md` |
| P06 | Full Stack App Deployment | `DOCKER_SWARM/PRACTICALS/P06_full_stack_app.md` |

---

## Kubernetes Curriculum

| # | Topic | File |
|---|-------|------|
| 01 | Introduction & Why Kubernetes | `KUBERNETES/01_INTRO.md` |
| 02 | Architecture Deep Dive | `KUBERNETES/02_ARCHITECTURE.md` |
| 03 | Pods — The Atomic Unit | `KUBERNETES/03_PODS.md` |
| 04 | Deployments & ReplicaSets | `KUBERNETES/04_DEPLOYMENTS.md` |
| 05 | Services & DNS | `KUBERNETES/05_SERVICES.md` |
| 06 | Networking & CNI | `KUBERNETES/06_NETWORKING.md` |
| 07 | Storage: PV, PVC, StorageClass | `KUBERNETES/07_STORAGE.md` |
| 08 | ConfigMaps & Secrets | `KUBERNETES/08_CONFIG_SECRETS.md` |
| 09 | Namespaces & RBAC | `KUBERNETES/09_NAMESPACES_RBAC.md` |
| 10 | Helm — Package Manager | `KUBERNETES/10_HELM.md` |
| 11 | Ingress & TLS | `KUBERNETES/11_INGRESS.md` |
| 12 | Autoscaling: HPA, VPA, KEDA | `KUBERNETES/12_AUTOSCALING.md` |
| 13 | StatefulSets & Databases | `KUBERNETES/13_STATEFULSETS.md` |
| 14 | Monitoring: Prometheus + Grafana | `KUBERNETES/14_MONITORING.md` |
| 15 | CI/CD Integration | `KUBERNETES/15_CICD.md` |

### Practicals
| # | Lab | File |
|---|-----|------|
| P01 | Cluster Setup (local + cloud) | `KUBERNETES/PRACTICALS/P01_cluster_setup.md` |
| P02 | First Deployment | `KUBERNETES/PRACTICALS/P02_first_deployment.md` |
| P03 | Services & Networking | `KUBERNETES/PRACTICALS/P03_services_networking.md` |
| P04 | ConfigMaps & Secrets | `KUBERNETES/PRACTICALS/P04_configmaps_secrets.md` |
| P05 | Persistent Storage | `KUBERNETES/PRACTICALS/P05_persistent_storage.md` |
| P06 | RBAC & Security | `KUBERNETES/PRACTICALS/P06_rbac.md` |
| P07 | Helm Charts | `KUBERNETES/PRACTICALS/P07_helm_charts.md` |
| P08 | HPA & Autoscaling | `KUBERNETES/PRACTICALS/P08_autoscaling.md` |
| P09 | StatefulSet with PostgreSQL | `KUBERNETES/PRACTICALS/P09_statefulset_postgres.md` |
| P10 | Ingress with TLS | `KUBERNETES/PRACTICALS/P10_ingress_tls.md` |
| P11 | Monitoring Stack | `KUBERNETES/PRACTICALS/P11_monitoring_prometheus.md` |
| P12 | Full Microservices App | `KUBERNETES/PRACTICALS/P12_full_microservices_app.md` |

---

## Recommended Tools to Install

```bash
# Docker (already have)
docker --version

# kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

# minikube (local k8s)
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64

# kind (k8s in docker)
go install sigs.k8s.io/kind@v0.22.0

# helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# k9s (terminal UI for k8s)
brew install derailed/k9s/k9s
```

## Progress Tracker

- [ ] Docker Swarm Phase complete
- [ ] Kubernetes Core Phase complete
- [ ] Kubernetes Advanced Phase complete
- [ ] Production Patterns Phase complete
- [ ] CKA exam ready (optional)
