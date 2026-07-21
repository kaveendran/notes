# Capstone Build Log

Track every week here. One entry per week. Be brutally honest.

---

## How to Use This Log

At the end of each week write:
1. What you built / completed
2. What broke and how you fixed it
3. What you skipped (and why)
4. What's blocked and what you need to unblock it
5. Next week's specific goal

---

## Month 11 — Data Layer

### Week 1 (Date: _______)
**Goal:** Event producer scripts + Kafka topics + Avro schemas

What I completed:
- [ ] Kafka cluster running on kind/Minikube (Strimzi operator)
- [ ] Schema Registry deployed
- [ ] Avro schema written for primary event type
- [ ] Python producer generating simulated events
- [ ] Topics created with correct partition count and retention

What broke:

How I fixed it:

What I skipped:

Blocked on:

Next week goal:

---

### Week 2 (Date: _______)
**Goal:** Spark Structured Streaming → Iceberg

What I completed:
- [ ] Spark job reads from Kafka
- [ ] Avro deserialization working
- [ ] Events writing to Iceberg table
- [ ] Iceberg table queryable with time travel
- [ ] MinIO (or S3) working as object storage backend

What broke:

How I fixed it:

Blocked on:

Next week goal:

---

### Week 3 (Date: _______)
**Goal:** dbt models + tests

What I completed:
- [ ] dbt connected to Iceberg (via Trino or Spark backend)
- [ ] 3+ staging models built and tested
- [ ] 2+ mart models (aggregations)
- [ ] 10+ dbt tests passing
- [ ] dbt docs generated

What broke:

How I fixed it:

Blocked on:

Next week goal:

---

### Week 4 (Date: _______)
**Goal:** End-to-end data layer smoke test

What I completed:
- [ ] Producer → Kafka → Spark → Iceberg → dbt: full pipeline runs clean
- [ ] dbt tests all green
- [ ] Spark job survives a restart (checkpointing works)
- [ ] Architecture diagram for data layer drawn

Blockers resolved:

Month 11 retrospective:

---

## Month 12 — ML Layer

### Week 5 (Date: _______)
**Goal:** Feast feature store

What I completed:
- [ ] Feature views defined for primary entities
- [ ] Airflow DAG for nightly materialization
- [ ] Training dataset retrieved from Feast (point-in-time correct)
- [ ] Online features served from Redis

What broke:

How I fixed it:

---

### Week 6 (Date: _______)
**Goal:** Kubeflow training pipeline

What I completed:
- [ ] Kubeflow Pipelines set up in cluster
- [ ] All 5 pipeline steps defined as components
- [ ] Pipeline runs end-to-end without errors
- [ ] Best model registered in MLflow

What broke:

How I fixed it:

---

### Week 7 (Date: _______)
**Goal:** Fine-tuned LLM + RAG

What I completed:
- [ ] Fine-tuned model deployed (QLoRA checkpoint loaded)
- [ ] RAG pipeline with Weaviate running
- [ ] LangGraph agent with tool use working
- [ ] RAGAS evaluation scores recorded (baseline)

What broke:

How I fixed it:

---

### Week 8 (Date: _______)
**Goal:** Drift monitoring + automated retraining

What I completed:
- [ ] Evidently running daily comparison
- [ ] Drift scores exported to Prometheus
- [ ] Grafana alert configured
- [ ] Airflow trigger for retraining on drift threshold

Month 12 retrospective:

---

## Month 13 — Serving + Platform

### Week 9 (Date: _______)
**Goal:** vLLM + Triton + FastAPI gateway

What I completed:
- [ ] vLLM deployed and serving fine-tuned model
- [ ] Triton deployed and serving traditional models
- [ ] FastAPI gateway routing to both
- [ ] End-to-end API call working from outside the cluster

---

### Week 10 (Date: _______)
**Goal:** Terraform + CI/CD

What I completed:
- [ ] Full infrastructure defined in Terraform
- [ ] State stored in S3 + DynamoDB
- [ ] GitHub Actions: plan on PR, apply on merge
- [ ] Tested: destroy cluster and recreate with one command

---

### Week 11 (Date: _______)
**Goal:** Full observability

What I completed:
- [ ] Prometheus scraping all services
- [ ] Grafana dashboards built and exported as JSON
- [ ] Loki aggregating all logs
- [ ] OTel traces flowing to Tempo
- [ ] Grafana alert → Slack working

---

### Week 12 (Date: _______)
**Goal:** Load testing + performance hardening

What I completed:
- [ ] Load tested API (k6 or Locust): P95 latency acceptable under load
- [ ] Fixed 3 performance issues found during load test
- [ ] All pods have resource limits and requests
- [ ] HPA tested: scales up under load, scales down when quiet

Month 13 retrospective:

---

## Month 14 — Polish + Publish

### Week 13 (Date: _______)
**Goal:** Documentation

What I completed:
- [ ] Architecture diagram (draw.io)
- [ ] README: what it does, how to run, how to deploy
- [ ] Cost breakdown for AWS deployment
- [ ] Code review: remove any hardcoded secrets, clean up TODO comments

---

### Week 14 (Date: _______)
**Goal:** Public release

What I completed:
- [ ] GitHub repo public
- [ ] Blog post draft written
- [ ] Blog post published (Medium / Substack / personal site)
- [ ] Demo video recorded (Loom, 5 minutes)
- [ ] LinkedIn post announcing the project

---

### Week 15-16 (Date: _______)
**Goal:** Applications

- [ ] Resume updated with capstone as primary project
- [ ] LinkedIn updated
- [ ] Applied to 10 Data Engineer roles
- [ ] Applied to 10 MLOps Engineer roles
- [ ] Applied to 5 Platform / ML Infrastructure Engineer roles
- [ ] Cold outreach to 20 engineers at target companies

---

## Lessons Learned (Fill as You Go)

_Write down every non-obvious thing you figure out. Future you will thank present you._

- 
-
-
