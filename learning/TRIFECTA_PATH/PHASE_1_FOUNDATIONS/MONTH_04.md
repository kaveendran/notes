# Month 4 — Snowflake + MLflow + Kubernetes Hands-On

**Goal:** Cloud data warehouse, experiment tracking, Kubernetes depth. First cert prep.

---

## Week 1 — Snowflake Deep Dive

### What to Learn
- Architecture: virtual warehouses, cloud services layer, storage layer
- Virtual warehouse sizing: XS through 4XL, auto-suspend and auto-resume
- Micro-partitioning: how Snowflake stores data, partition pruning
- Query performance: clustering keys, result cache, warehouse cache
- Time travel: `AT`, `BEFORE` clauses, `UNDROP`
- Data sharing: secure views, direct sharing between accounts
- Snowpipe: continuous data loading from S3
- dbt + Snowflake integration: connecting your dbt project to Snowflake

### Resource
- Snowflake free trial (30-day, no credit card required)
- Snowflake documentation + Snowflake University free courses

### Practice Tasks
- [ ] Create a Snowflake trial account. Load the TPC-H sample data.
- [ ] Write 5 queries using window functions on Snowflake
- [ ] Connect your dbt project to Snowflake. Run your models in Snowflake.
- [ ] Use time travel to query a table as it was 10 minutes ago
- [ ] Analyze query history, identify a slow query, add a clustering key

### Done When
- [ ] Understand why Snowflake separates compute from storage
- [ ] Can explain micro-partitioning in an interview

---

## Week 2 — MLflow: Experiment Tracking + Model Registry

### What to Learn
- MLflow components: Tracking, Projects, Models, Registry
- `mlflow.start_run()`: logging params, metrics, artifacts
- Autologging: `mlflow.sklearn.autolog()`, `mlflow.pytorch.autolog()`
- Model registry: registering models, staging (Staging → Production → Archived)
- Model serving: `mlflow models serve` for local serving
- Remote tracking server: run MLflow server backed by S3 (artifacts) + PostgreSQL (metadata)
- Comparing runs in the MLflow UI

### Resource
- MLflow docs: https://mlflow.org/docs/latest/index.html
- Databricks Community Edition (free): https://community.cloud.databricks.com/

### Practice Tasks
- [ ] Instrument your Month 3 training script with MLflow logging
- [ ] Run 10 experiments varying hyperparameters. Compare in the UI.
- [ ] Register the best model in the MLflow Model Registry
- [ ] Set up MLflow tracking server backed by S3 + PostgreSQL (use Docker Compose)
- [ ] Load a model from the registry and serve it via FastAPI

### Done When
- [ ] Every training run is tracked. Can reproduce any run by run ID.
- [ ] Model registry has at least one model in "Production" stage

---

## Week 3 — Kubernetes: Beyond the Basics

### What to Learn
- Resource requests and limits: `requests.cpu`, `limits.memory` — why they matter
- Liveness and readiness probes: how K8s knows your pod is healthy
- Rolling updates and rollbacks: `RollingUpdate` strategy, `kubectl rollout undo`
- Persistent Volumes (PV) and Persistent Volume Claims (PVC)
- StatefulSets: for databases and stateful workloads
- Horizontal Pod Autoscaler (HPA): scale based on CPU/memory
- Namespaces for environment isolation (dev, staging, prod)
- Helm basics: what charts are, `helm install`, `helm upgrade`, values files

### Practice Tasks
- [ ] Deploy PostgreSQL as a StatefulSet with a PVC on Minikube
- [ ] Add liveness and readiness probes to your FastAPI deployment
- [ ] Configure HPA: scale your FastAPI deployment when CPU > 50%
- [ ] Do a rolling update of your deployment with zero downtime
- [ ] Install your FastAPI app using Helm (write a basic chart)

### Done When
- [ ] Have PostgreSQL running as StatefulSet with persistent data
- [ ] Have HPA configured and tested

---

## Week 4 — dbt Certification Prep + Exam

### What to Study
- dbt model materializations and when to use each
- Incremental models: `is_incremental()`, unique key, merge vs append strategies
- dbt tests: generic vs singular tests, custom test severity
- Sources: freshness tests, source definitions
- Macros: Jinja templating, `run_query()`, dispatch
- dbt docs and lineage graph
- Packages: `dbt_utils`, `dbt_expectations`
- Environment and target management: `profiles.yml`, `--target` flag

### Resource
- dbt Learn: https://courses.getdbt.com/ (complete the Analytics Engineering path)
- dbt Certification: https://www.getdbt.com/certifications/analytics-engineer/

### Practice Tasks
- [ ] Complete all dbt Learn courses
- [ ] Build a full dbt project with: 3+ sources, 8+ models, 10+ tests, macros, and docs
- [ ] Practice exam questions (available on the dbt community forum)
- [ ] **Take the dbt Analytics Engineering certification exam**

### Done When
- [ ] dbt certification in hand ($200 well spent)

---

## Month 4 Exit Milestone

**The Full Phase 1 Pipeline — all connected:**

```
Schedule (Airflow DAG)
  → Ingest raw data to S3
  → Transform with dbt in Snowflake
  → Train PyTorch model (MLflow tracks experiment)
  → Register best model in MLflow Model Registry
  → Serve registered model via FastAPI in Docker
  → Running on Kubernetes (Minikube)
  → Liveness + readiness probes live
```

This is a miniature production ML platform. Put it on GitHub. Write a README with an architecture diagram. This is portfolio piece #2.

---

## Next: Phase 2 Deep Dive
→ [[../PHASE_2_DEEP_DIVE/DATA_ENG/KAFKA]]
