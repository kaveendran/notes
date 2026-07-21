# Certifications Roadmap

Certifications add documented salary premiums. Take them in this order — each one builds on the previous.

---

## The Stack

| # | Cert | When | Cost | Salary Impact | Provider |
|---|------|------|------|--------------|----------|
| 1 | dbt Analytics Engineering | Month 4 | $200 | Validates data stack depth | dbt Labs |
| 2 | AWS Solutions Architect Associate (SAA-C03) | Month 6 | $300 | Entry gate for cloud roles | AWS |
| 3 | CKA — Certified Kubernetes Administrator | Month 10 | $395 | +$15K-$25K documented | CNCF / LF |
| 4 | AWS Data Engineer Associate (DEA-C01) | Month 12 | $300 | Validates data engineering on AWS | AWS |
| 5 | CKAD — Certified Kubernetes Application Developer | Month 13 | $395 | Complements CKA for full K8s profile | CNCF / LF |
| 6 | AWS Machine Learning Specialty (MLS-C01) | Month 15 | $300 | Signals ML infra depth on AWS | AWS |

**Total investment: ~$1,890**
**Documented salary impact: $15K-$40K per year**
This is the highest-ROI $1,890 you will ever spend.

---

## Cert 1: dbt Analytics Engineering

**When:** After Month 4 (you'll have built a full dbt project)
**Format:** 65 questions, 120 minutes, online proctored
**Register:** https://www.getdbt.com/certifications/analytics-engineer/

### What to Study
- dbt model materializations: view, table, incremental, ephemeral
- Incremental strategies: `append`, `merge`, `delete+insert`, `insert_overwrite`
- Sources: freshness tests, `source()` macro
- Tests: generic (not_null, unique, accepted_values, relationships) + singular tests
- Jinja: variables, macros, `run_query()`, `execute`
- `ref()` function and the DAG lineage
- dbt packages: `dbt_utils`, `dbt_expectations`
- Snapshots: SCD Type 2 with dbt
- Exposures and metrics layer

### Practice
- [ ] Complete all dbt Learn courses (free)
- [ ] Build a project with snapshots, 3+ macros, custom tests, and exposures
- [ ] Pass 2 practice tests with >80%

---

## Cert 2: AWS Solutions Architect Associate (SAA-C03)

**When:** After Month 6 (you'll have built on AWS)
**Format:** 65 questions, 130 minutes, online proctored
**Register:** https://aws.amazon.com/certification/certified-solutions-architect-associate/

### High-Weight Topics
- **VPC:** subnets (public/private), route tables, NAT Gateway, VPC endpoints, VPC peering, Transit Gateway
- **IAM:** policies (identity vs resource), roles, STS, permission boundaries, SCPs in AWS Organizations
- **EC2:** instance types, placement groups, spot vs on-demand vs reserved, Auto Scaling Groups
- **S3:** storage classes (Standard, IA, Glacier), lifecycle policies, bucket policies, replication, presigned URLs
- **RDS/Aurora:** Multi-AZ vs Read Replicas, Aurora Serverless, backup and restore
- **ECS/EKS:** when to use each, Fargate vs EC2 launch type
- **Networking:** Route 53 (routing policies), CloudFront, API Gateway, ALB vs NLB
- **Security:** KMS, Secrets Manager, WAF, Shield, Security Groups vs NACLs
- **High availability patterns:** multi-AZ, multi-region, disaster recovery strategies (RTO/RPO)

### Practice
- [ ] Stephane Maarek's SAA course (Udemy — wait for sale, usually $15)
- [ ] Tutorials Dojo practice exams (6 full exams)
- [ ] Score >80% on 3 consecutive practice exams before attempting the real thing

---

## Cert 3: CKA — Certified Kubernetes Administrator

**When:** End of Month 10 (you'll have done Month 9 full K8s deep dive)
**Format:** 2 hours, 15-20 performance-based tasks in a live cluster
**Register:** https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/

### Exam Tips
- This is performance-based, not multiple choice. You type `kubectl` commands in a real cluster.
- You CAN use https://kubernetes.io/docs during the exam. Set up bookmarks before exam day.
- Speed matters. Practice until `kubectl` commands are muscle memory.
- Set your `kubectl` context correctly before each task (the exam has multiple clusters).

### Must-Know Commands (Practice Until Instant)
```bash
# Context management
kubectl config get-contexts
kubectl config use-context <name>

# Quick resource creation (use --dry-run to get YAML, then edit)
kubectl run nginx --image=nginx --dry-run=client -o yaml > pod.yaml
kubectl create deployment web --image=nginx --replicas=3 --dry-run=client -o yaml

# Debugging
kubectl describe pod <name>
kubectl logs <pod> --previous
kubectl exec -it <pod> -- /bin/sh
kubectl get events --sort-by=.lastTimestamp

# Resource management
kubectl top nodes
kubectl top pods --all-namespaces

# RBAC
kubectl create serviceaccount my-sa
kubectl create role pod-reader --verb=get,list --resource=pods
kubectl create rolebinding read-pods --role=pod-reader --serviceaccount=default:my-sa

# Scale + rollout
kubectl scale deployment web --replicas=5
kubectl rollout status deployment/web
kubectl rollout undo deployment/web
```

### Recommended Study Path
1. KodeKloud CKA course + practice labs (best hands-on labs available)
2. Killer.sh simulator (2 free sessions included with exam purchase) — do these TWICE
3. `kubectl` command practice daily for 2 weeks before exam

---

## Cert 4: AWS Data Engineer Associate (DEA-C01)

**When:** Month 12 (after you've built the data pipeline layers)
**Format:** 65 questions, 130 minutes
**Register:** https://aws.amazon.com/certification/certified-data-engineer-associate/

### Key Topics
- AWS Glue: ETL jobs, Glue Catalog, crawlers, Glue Studio
- Amazon Kinesis: Kinesis Data Streams vs Firehose vs Analytics
- Amazon MSK (Managed Kafka): configuration, scaling, monitoring
- Amazon Redshift: distribution styles (KEY, ALL, EVEN), sort keys, Redshift Spectrum
- AWS Lake Formation: column-level security, data catalog, cross-account access
- Amazon EMR: cluster types, instance fleets, Spark on EMR
- Amazon Athena: querying S3 with SQL, partitioning, Iceberg support
- S3 data organization: partitioning strategies for Athena/Glue performance
- AWS Step Functions: orchestrating data pipelines
- Data security: encryption at rest vs in transit, KMS key management for data services

---

## Cert 5: CKAD — Certified Kubernetes Application Developer

**When:** Month 13
**Format:** 2 hours, performance-based tasks
**Register:** Same as CKA

CKAD complements CKA. Where CKA focuses on administering the cluster, CKAD focuses on deploying and managing applications. Together they signal complete Kubernetes ownership.

**Key topics beyond CKA:** multi-container pod patterns (sidecar, init containers, ambassador), jobs and cronjobs, resource quotas, pod disruption budgets, service accounts in application context.

---

## Cert 6: AWS Machine Learning Specialty (MLS-C01)

**When:** Month 15
**Format:** 65 questions, 180 minutes
**Register:** https://aws.amazon.com/certification/certified-machine-learning-specialty/

### Key Topics
- SageMaker: training jobs, hyperparameter tuning, endpoints, pipelines, model registry
- SageMaker built-in algorithms: XGBoost, Linear Learner, DeepAR, BlazingText
- Data preparation: SageMaker Data Wrangler, Feature Store, Ground Truth (labeling)
- Model deployment: real-time endpoints, batch transform, serverless inference, async inference
- MLOps on AWS: SageMaker Pipelines, SageMaker Projects (MLOps templates)
- Model monitoring: SageMaker Model Monitor (data drift, bias, explainability)
- Security: VPC for SageMaker, IAM for SageMaker, encryption

---

## The Cert Wall of Shame

Certifications you should NOT spend time on right now:
- **AWS Cloud Practitioner:** Too basic. Waste of time if you're going for SAA.
- **Google Cloud certifications:** Fine, but AWS dominates ML/data market share. Do AWS first.
- **CompTIA anything:** Below the level you're targeting.
- **Microsoft Azure certs:** Worth adding after AWS once you're employed.

---

## Tracking

| Cert | Study Started | Practice Score | Exam Date | Pass/Fail | Badge Link |
|------|---------------|----------------|-----------|-----------|------------|
| dbt Analytics Eng | | | | | |
| AWS SAA | | | | | |
| CKA | | | | | |
| AWS Data Eng Assoc | | | | | |
| CKAD | | | | | |
| AWS ML Specialty | | | | | |
