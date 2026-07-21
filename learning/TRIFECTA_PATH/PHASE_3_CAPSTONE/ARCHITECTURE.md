# Phase 3 — Capstone: Real-Time ML Platform

**Months 11-14.** This is the project that gets you hired.

---

## Pick Your Domain

Choose ONE domain for the LLM use case. The technical architecture is the same regardless.

| Option | Description | Why It's Good for Portfolio |
|--------|-------------|----------------------------|
| **Financial News → Trading Signals** | Kafka ingests news feeds. LLM extracts sentiment + entities. ML model scores market impact. | Finance pays the most. Shows domain awareness. |
| **E-commerce Clickstream → Recommendations** | Kafka ingests user events. Real-time feature computation. RAG-powered search + personalization. | Universal domain. Easy to get data (public datasets). |
| **Log Intelligence Platform** | Kafka ingests application logs. LLM classifies anomalies. Alert + root cause suggestion. | Every company has logs. Immediately relatable to interviewers. |
| **Customer Support Automation** | Kafka ingests tickets. Fine-tuned LLM handles Tier 1. Escalation routing ML model. | Clear business value. Easy to demo. |

**Recommendation:** Log Intelligence Platform — it's meta (you're using your own stack to monitor itself), every company needs it, and it demonstrates all three disciplines clearly.

---

## Full Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        DATA LAYER                           │
│                                                             │
│  Event Producers                                            │
│  (Python scripts simulating your domain events)             │
│       │                                                     │
│       ▼                                                     │
│  Kafka Cluster (Strimzi on K8s)                             │
│  Topics: raw-events, enriched-events, dl-events             │
│  Schema Registry (Avro schemas for all topics)              │
│       │                                                     │
│       ▼                                                     │
│  Spark Structured Streaming                                 │
│  - Parses and validates events                              │
│  - Enriches with dimension data (joins)                     │
│  - Writes to Apache Iceberg (on S3/MinIO)                   │
│       │                                                     │
│       ▼                                                     │
│  Apache Iceberg Tables                                      │
│  - raw_events (partitioned by day + hour)                   │
│  - enriched_events (partitioned by day + category)          │
│  - feature_snapshots (for training data)                    │
│       │                                                     │
│       ▼                                                     │
│  dbt Transformations                                        │
│  - staging models (clean raw data)                          │
│  - mart models (business aggregations)                      │
│  - 20+ dbt tests                                            │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                         ML LAYER                            │
│                                                             │
│  Feast Feature Store                                        │
│  - Offline: reads from Iceberg (training)                   │
│  - Online: Redis (real-time serving)                        │
│  - Materialization: Airflow DAG runs nightly               │
│       │                                                     │
│       ▼                                                     │
│  Training Pipeline (Kubeflow Pipelines)                     │
│  Step 1: data_validation (Great Expectations)               │
│  Step 2: feature_engineering (Feast retrieval)              │
│  Step 3: model_training (PyTorch or sklearn)                │
│  Step 4: model_evaluation (compare vs. current production)  │
│  Step 5: conditional_registration (if better → register)    │
│       │                                                     │
│       ▼                                                     │
│  MLflow Model Registry                                      │
│  - Staging → Production → Archived lifecycle                │
│  - Every experiment tracked                                 │
│       │                                                     │
│       ▼                                                     │
│  Fine-Tuned LLM (QLoRA on Llama 3.2)                       │
│  - Fine-tuned for your chosen domain                        │
│  - RAG pipeline with Weaviate vector DB                     │
│  - LangGraph agent with tool use                            │
│       │                                                     │
│       ▼                                                     │
│  Evidently AI (Drift Monitoring)                            │
│  - Runs daily on production vs. reference data              │
│  - Exposes metrics to Prometheus                            │
│  - Triggers retraining when drift > threshold               │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                      SERVING LAYER                          │
│                                                             │
│  vLLM (LLM serving)                                         │
│  Triton Inference Server (traditional ML models)            │
│       │                                                     │
│       ▼                                                     │
│  FastAPI Gateway                                            │
│  - Auth (API key or JWT)                                    │
│  - Rate limiting                                            │
│  - Routes to vLLM or Triton based on request type           │
│  - Streaming responses for LLM endpoints                    │
│       │                                                     │
│       ▼                                                     │
│  Kubernetes (EKS)                                           │
│  - HPA on all deployments                                   │
│  - Liveness + readiness probes everywhere                   │
│  - GPU node pool for vLLM                                   │
│  - Resource limits on all pods                              │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                     PLATFORM LAYER                          │
│                                                             │
│  Terraform                                                  │
│  - EKS cluster, S3, RDS, Redis, ECR — all provisioned       │
│  - CI/CD: plan on PR, apply on merge                        │
│                                                             │
│  Helm Charts                                                │
│  - One chart per service, versioned                         │
│  - values-dev.yaml, values-prod.yaml                        │
│                                                             │
│  GitHub Actions CI/CD                                       │
│  - lint → test → build image → push to ECR → deploy to K8s  │
│                                                             │
│  Observability (LGTM Stack)                                 │
│  - Prometheus: all four golden signals + ML metrics          │
│  - Grafana: platform dashboard + ML dashboard                │
│  - Loki: all pod logs aggregated                            │
│  - Tempo: distributed traces via OTel                       │
│  - Alerts: Slack notifications for critical issues          │
└─────────────────────────────────────────────────────────────┘
```

---

## Build Schedule (Months 11-14)

### Month 11 — Data Layer
- [ ] Week 1: Event producer scripts, Kafka topics and schemas defined
- [ ] Week 2: Spark Streaming consumer writing to Iceberg
- [ ] Week 3: dbt models and tests for the transformation layer
- [ ] Week 4: End-to-end data layer working. Events flow from producer → Iceberg → dbt analytics.

### Month 12 — ML Layer
- [ ] Week 1: Feast feature views defined, materialization pipeline working
- [ ] Week 2: Kubeflow training pipeline (all 5 steps working)
- [ ] Week 3: Fine-tuned LLM with RAG pipeline deployed
- [ ] Week 4: Evidently monitoring + automated retraining trigger

### Month 13 — Serving + Platform
- [ ] Week 1: vLLM + Triton deployed. FastAPI gateway routing to both.
- [ ] Week 2: Full Terraform for all infrastructure. CI/CD pipeline.
- [ ] Week 3: Full observability stack (Prometheus + Grafana + Loki + Tempo)
- [ ] Week 4: Load testing, fix performance bottlenecks, document everything

### Month 14 — Polish + Publish
- [ ] Architecture diagram (draw.io or Excalidraw)
- [ ] README with: what it does, architecture overview, how to run locally, how to deploy to AWS
- [ ] Cost breakdown: how much does this platform cost to run? (FinOps)
- [ ] Blog post published on Medium or Substack: "How I Built a Production ML Platform from Scratch"
- [ ] GitHub repo public and pinned on your profile
- [ ] Record a 5-minute demo video (Loom). Show the dashboard, show a request trace, show a model serving call.

---

## Deployment Options

**For the capstone, pick ONE:**

| Option | Cost | Pros | Cons |
|--------|------|------|------|
| **AWS EKS** (real) | $150-$300/month for the project duration | Real cloud deployment on resume | Costs money |
| **kind (K8s in Docker)** | Free | Free, runs on your laptop | "Local only" is a slight resume weakness |
| **Play with K8s** | Free | Zero cost | Limited to 4 hours per session |

**Recommendation:** Run locally with kind/Minikube for development. Deploy to AWS for 1-2 weeks for the demo, then tear it down. The demo video proves it ran on real cloud. Use Terraform to make spin-up/tear-down painless.

---

## What This Gets You in an Interview

When asked "tell me about a project you're proud of":

> "I built a real-time ML platform end-to-end. On the data side: Kafka ingesting events, Spark Structured Streaming writing to Apache Iceberg, dbt transformations with automated tests. On the ML side: a Feast feature store ensuring no training-serving skew, a Kubeflow pipeline handling training through model registration in MLflow, a fine-tuned Llama model with RAG serving domain-specific queries via vLLM. On the platform side: everything provisioned by Terraform, deployed with Helm on EKS, full observability with Prometheus, Grafana, and OpenTelemetry distributed tracing. I hold the CKA certification."

That answer ends the technical screening and moves you to offer discussion.

---

→ [[BUILD_LOG]]
