# The Trifecta Path: 18-Month Ruthless Roadmap

**Target Roles:** Data Engineer → MLOps Engineer → ML Platform Engineer
**Target Salary:** $160K-$220K (Month 18) → $200K-$280K (Year 3)
**Start Date:** ___________

---

## Why These Three Together

```
Raw Data → [Data Engineering] → Features → [ML Engineering] → Model → [Platform/MLOps] → Production
```

You become the engineer who owns the entire pipeline. Almost nobody does all three. That is the leverage.

---

## Full Phase Checklist

### Phase 0 — Audit (Week 1-2)
- [ ] Complete self-assessment in `PHASE_0_AUDIT/SELF_ASSESSMENT.md`
- [ ] Identify starting week in Phase 1 based on results
- [ ] Set weekly schedule (13 hrs minimum)

---

### Phase 1 — Foundations (Months 1-4)
- [ ] Month 1: Python + SQL + Linux + Git → `PHASE_1_FOUNDATIONS/MONTH_01.md`
- [ ] Month 2: Docker + Cloud + Basic ML → `PHASE_1_FOUNDATIONS/MONTH_02.md`
- [ ] Month 3: PyTorch + Data Pipelines + Kubernetes Intro → `PHASE_1_FOUNDATIONS/MONTH_03.md`
- [ ] Month 4: Snowflake + MLflow + K8s Hands-On → `PHASE_1_FOUNDATIONS/MONTH_04.md`
- [ ] **Phase 1 Milestone:** Full local pipeline — Airflow → dbt → PyTorch train → MLflow track → Docker serve → Kubernetes run

---

### Phase 2 — Deep Dive (Months 5-10)

**Data Engineering**
- [ ] Month 5: Kafka deep → `PHASE_2_DEEP_DIVE/DATA_ENG/KAFKA.md`
- [ ] Month 6: Lakehouse (Iceberg, Spark, Delta) → `PHASE_2_DEEP_DIVE/DATA_ENG/LAKEHOUSE.md`
- [ ] **Milestone:** Real-time Kafka → Spark Streaming → Iceberg → dbt pipeline

**ML Engineering**
- [ ] Month 7: LLM Engineering (Transformers, RAG, Fine-tuning) → `PHASE_2_DEEP_DIVE/ML_ENG/LLM_ENGINEERING.md`
- [ ] Month 8: Production MLOps (vLLM, Feature Stores, Monitoring) → `PHASE_2_DEEP_DIVE/ML_ENG/PRODUCTION_MLOPS.md`
- [ ] **Milestone:** Fine-tuned LLM + RAG served via vLLM on K8s with drift monitoring

**Platform Engineering**
- [ ] Month 9: Kubernetes Advanced + CKA Exam → `PHASE_2_DEEP_DIVE/PLATFORM_ENG/KUBERNETES_ADVANCED.md`
- [ ] Month 10: Observability + Terraform → `PHASE_2_DEEP_DIVE/PLATFORM_ENG/OBSERVABILITY.md` + `TERRAFORM_IAC.md`
- [ ] **Milestone:** Entire ML platform in Terraform. Full Prometheus + Grafana + OTel observability. CKA certified.

---

### Phase 3 — Capstone (Months 11-14)
- [ ] Architecture designed → `PHASE_3_CAPSTONE/ARCHITECTURE.md`
- [ ] Week-by-week build log → `PHASE_3_CAPSTONE/BUILD_LOG.md`
- [ ] Kafka cluster running on K8s (Strimzi operator)
- [ ] Spark Structured Streaming consumer live
- [ ] Iceberg tables on S3/GCS
- [ ] dbt transformations + data quality tests passing
- [ ] Feast feature store connected to Iceberg
- [ ] MLflow tracking + model registry live
- [ ] Training pipeline in Kubeflow/ZenML
- [ ] Fine-tuned LLM with RAG for chosen domain
- [ ] vLLM serving + FastAPI gateway deployed
- [ ] Horizontal pod autoscaling configured
- [ ] Full Terraform provisioning of entire stack
- [ ] Prometheus + Grafana + OTel observability live
- [ ] GitHub Actions CI/CD pipeline working
- [ ] Blog post / write-up published publicly

---

### Phase 4 — Certs + Jobs (Months 13-18)
- [ ] dbt Analytics Engineering cert (Month 4) → $200
- [ ] AWS Solutions Architect Associate (Month 6) → $300
- [ ] CKA (Month 10) → $395
- [ ] AWS Data Engineer Associate (Month 12) → $300
- [ ] CKAD (Month 13) → $395
- [ ] AWS Machine Learning Specialty (Month 15) → $300
- [ ] Resume built around capstone project
- [ ] Apply for Data Engineer roles (Month 14)
- [ ] Apply for MLOps Engineer roles (Month 15)
- [ ] Apply for Platform / ML Infrastructure Engineer roles (Month 16+)

---

## Weekly Schedule (Non-Negotiable)

| Day | Task | Hours |
|-----|------|-------|
| Monday | Theory + reading | 2 |
| Tuesday | Hands-on lab / project | 2 |
| Wednesday | Theory + reading | 2 |
| Thursday | Hands-on lab / project | 2 |
| Friday | Capstone build / week review | 2 |
| Saturday | Deep build session | 4 |
| Sunday | Rest (or catch-up only if behind) | — |

**Minimum: 13 hrs/week. Miss a week = extend that phase proportionally.**

---

## Danger Points — Know These Before You Hit Them

| Month | The Wall | How to Break Through |
|-------|----------|----------------------|
| 2 | Kubernetes feels impossible | Deploy ONE thing to Minikube. Complexity clicks after real deployment. |
| 4-5 | Kafka architecture is confusing | Draw it by hand 3 times. Read Confluent blog. Less complex than it looks. |
| 7 | PyTorch feels like black magic | Karpathy's videos x2. Then build micrograd from scratch. |
| 10 | Capstone feels overwhelming | Start with 20% of architecture. Get Kafka + one service working. Add components. |
| 13-14 | Job rejections | Your capstone is your moat. Rejections = sharpen interview skills, not stop. |

---

## The Statement That Gets You Hired (Month 18 Target)

> "I built and operate an end-to-end ML platform — real-time Kafka ingestion, Spark streaming into a lakehouse, feature store feeding model training pipelines, LLM fine-tuning with RAG, model serving at scale with vLLM on Kubernetes, full observability, and Terraform-provisioned infrastructure. I hold CKA and AWS certifications."

---

## Related Directories
- [[PHASE_0_AUDIT/SELF_ASSESSMENT]]
- [[PHASE_1_FOUNDATIONS/MONTH_01]]
- [[PHASE_1_FOUNDATIONS/MONTH_02]]
- [[PHASE_1_FOUNDATIONS/MONTH_03]]
- [[PHASE_1_FOUNDATIONS/MONTH_04]]
- [[PHASE_2_DEEP_DIVE/DATA_ENG/KAFKA]]
- [[PHASE_2_DEEP_DIVE/DATA_ENG/LAKEHOUSE]]
- [[PHASE_2_DEEP_DIVE/ML_ENG/LLM_ENGINEERING]]
- [[PHASE_2_DEEP_DIVE/ML_ENG/PRODUCTION_MLOPS]]
- [[PHASE_2_DEEP_DIVE/PLATFORM_ENG/KUBERNETES_ADVANCED]]
- [[PHASE_2_DEEP_DIVE/PLATFORM_ENG/OBSERVABILITY]]
- [[PHASE_2_DEEP_DIVE/PLATFORM_ENG/TERRAFORM_IAC]]
- [[PHASE_3_CAPSTONE/ARCHITECTURE]]
- [[PHASE_3_CAPSTONE/BUILD_LOG]]
- [[PHASE_4_CERTS_JOBS/CERTIFICATIONS]]
- [[PHASE_4_CERTS_JOBS/JOB_HUNT]]
- [[WEEKLY_LOG/TEMPLATE]]
