# Month 3 — PyTorch + Data Pipelines + Kubernetes Intro

**Goal:** Deep learning foundations, first real data pipeline, Kubernetes basics.

---

## Week 1 — PyTorch Fundamentals

### What to Learn
- Tensors: creation, operations, broadcasting, device (CPU vs GPU)
- Autograd: computational graphs, `.backward()`, gradient accumulation
- `nn.Module`: building models, `forward()`, parameters, layers
- Loss functions: CrossEntropyLoss, MSELoss, BCEWithLogitsLoss
- Optimizers: SGD, Adam, AdamW — what they do differently
- Training loop: forward pass → loss → backward → step → zero_grad
- DataLoader and Dataset: custom datasets, batching, shuffling, num_workers
- Model saving and loading: `state_dict`, `torch.save`, `torch.load`
- Learning rate schedulers: StepLR, CosineAnnealingLR

### Resource
- fast.ai Practical Deep Learning Part 1 (free): https://course.fast.ai/
- Andrej Karpathy YouTube — "The spelled-out intro to neural networks and backpropagation"

### Practice Tasks
- [ ] Train a CNN on MNIST from scratch. Achieve >98% accuracy.
- [ ] Write a custom Dataset class for any dataset of your choice
- [ ] Implement early stopping manually in your training loop
- [ ] Save the best model checkpoint during training

### Done When
- [ ] Can write a training loop from scratch without referencing docs
- [ ] Understand what happens in `loss.backward()` at a conceptual level

---

## Week 2 — Data Pipelines: dbt + Airflow

### What to Learn
**dbt (data build tool):**
- What dbt does: transforms raw data in your warehouse using SQL
- Project structure: models, sources, seeds, tests, macros
- Model materializations: view, table, incremental
- dbt tests: `not_null`, `unique`, `accepted_values`, `relationships`
- dbt docs: `dbt docs generate && dbt docs serve`
- Jinja templating in dbt models
- `ref()` and `source()` macros

**Airflow:**
- DAGs: directed acyclic graphs, what they represent
- Operators: PythonOperator, BashOperator, PostgresOperator
- TaskFlow API: `@dag`, `@task` decorators
- XComs: passing data between tasks
- Scheduling: cron expressions
- Local setup with Docker Compose

### Resources
- dbt Learn free courses: https://courses.getdbt.com/
- Airflow docs: https://airflow.apache.org/docs/

### Practice Tasks
- [ ] Set up dbt locally with DuckDB (no cloud needed). Build 3 models with tests.
- [ ] Set up Airflow with Docker Compose. Write a DAG with 4 tasks.
- [ ] Write an incremental dbt model
- [ ] Write a dbt test that checks no revenue can be negative

### Done When
- [ ] Understand the difference between a dbt model and a view
- [ ] Have a working Airflow DAG running on a schedule

---

## Week 3 — Kubernetes Fundamentals

### What to Learn
- Why Kubernetes: what problems it solves vs Docker Compose
- Core objects: Pod, Deployment, ReplicaSet, Service, Namespace
- Service types: ClusterIP, NodePort, LoadBalancer
- ConfigMaps and Secrets
- kubectl: key commands (`get`, `describe`, `logs`, `exec`, `apply`, `delete`)
- YAML manifests: how to write them for Deployments and Services
- Minikube: local Kubernetes cluster for development
- Ingress: routing external traffic to services

### Resource
- *Kubernetes Up and Running* — Burns, Beda, Hightower (Ch. 1-8)
- Minikube: https://minikube.sigs.k8s.io/docs/start/

### Practice Tasks
- [ ] Install Minikube. Start a cluster.
- [ ] Deploy your FastAPI ML model (from Month 2) to Minikube via a Deployment YAML
- [ ] Expose it via a Service (NodePort). Call the API from your browser.
- [ ] Scale the deployment to 3 replicas with one command
- [ ] Write a ConfigMap that stores your model configuration, mount it into the pod

### Done When
- [ ] Have a running deployment on Minikube
- [ ] Understand the difference between a Pod and a Deployment

---

## Week 4 — Integration: Airflow DAG that Trains and Registers a Model

### Build This
An Airflow DAG with these tasks (chained):
1. `extract_data`: Download a dataset from S3 (or URL), save to `/tmp`
2. `validate_data`: Check row count, check for nulls, fail the DAG if checks fail
3. `transform_data`: Run simple feature engineering with pandas
4. `train_model`: Train a PyTorch or sklearn model, log metrics
5. `register_model`: Save model artifact to S3 with timestamp in filename

### Practice Tasks
- [ ] DAG runs end-to-end without errors
- [ ] If validation fails, DAG fails loudly (not silently)
- [ ] Model artifact appears in S3 after successful run
- [ ] DAG runs on a schedule (every Sunday at midnight)

### Done When
- [ ] Full pipeline runs automatically on schedule
- [ ] Can explain every task in the DAG

---

## Month 3 Exit Milestone

**A scheduled Airflow DAG that trains a model and pushes it to S3, with the model served by your FastAPI container on Minikube.**

Two systems that talk to each other. This is the beginning of the end-to-end picture.
