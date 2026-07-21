# Job Hunt Strategy

**Start applying Month 14.** Not before — your capstone needs to exist. Not after — momentum is everything.

---

## Target Role Sequence

Apply in this order. Each role is slightly easier to land than the next, and each one sets you up for the next salary jump.

| Phase | Role | Timing | Expected Salary | Why This Order |
|-------|------|--------|----------------|----------------|
| 1st job | Data Engineer | Month 14-15 | $120K-$145K | Fastest to hire. Sets foundation. |
| Promotion/Job 2 | MLOps Engineer | Month 16-18 or Year 2 | $160K-$200K | Capstone + 6 months data eng experience |
| Promotion/Job 3 | ML Platform / ML Infrastructure Engineer | Year 2-3 | $200K-$280K | Full trifecta profile demonstrated |

**Do not hold out for the perfect role.** Getting employed starts the clock. 6 months of real experience is worth more than 6 more months of personal projects.

---

## Resume Rules

### The One Rule
Your capstone is the entire resume. Everything else supports it.

### Structure
```
[Name] | [LinkedIn] | [GitHub] | [Email]

SUMMARY (3 lines max)
ML Platform Engineer with hands-on experience building production data + ML + 
infrastructure systems. CKA certified. Built end-to-end real-time ML platform 
on Kubernetes with Kafka, Apache Iceberg, vLLM, and full observability.

SKILLS (keyword-optimized — these get parsed by ATS)
Languages: Python, SQL, Bash, HCL (Terraform)
Data: Apache Kafka, Spark, Apache Iceberg, Delta Lake, dbt, Airflow, Feast
ML: PyTorch, MLflow, Kubeflow Pipelines, vLLM, Triton, LangChain, LangGraph, Evidently
Platform: Kubernetes, Helm, Terraform, Docker, Prometheus, Grafana, OpenTelemetry
Cloud: AWS (EKS, S3, MSK, RDS, ECR, IAM)
Certifications: CKA, AWS SAA, dbt Analytics Engineering, AWS Data Engineer Associate

PROJECTS
Real-Time ML Platform (github.com/yourname/ml-platform)
Built a production-grade ML platform handling [X events/sec] in real time.
- Kafka (Strimzi) → Spark Structured Streaming → Apache Iceberg → dbt (20+ tests)
- Feast feature store eliminating training-serving skew across 3 model families
- Fine-tuned Llama 3.2 (QLoRA) with RAG pipeline, served at [X req/s] via vLLM
- Kubeflow training pipeline with automated drift-triggered retraining (Evidently AI)
- Full Terraform IaC, Helm charts, GitHub Actions CI/CD
- Observability: Prometheus + Grafana + Loki + OTel distributed tracing

[Previous project if any]

EXPERIENCE
[Any relevant work history — frame everything toward data/ML/infra]

EDUCATION
[Degree if applicable]
```

### What NOT to Do
- Do not list every tool you touched. Only list things you can defend in depth.
- Do not write "familiar with" or "exposure to." You either know it or you don't list it.
- Do not use a photo, age, or anything that invites bias.
- Do not use a fancy template. Clean, readable, parseable by ATS.

---

## Where to Apply

### Tier 1 — Highest Pay, Hardest to Get
- Google (DeepMind, Google Cloud, Core ML teams)
- Meta (PyTorch team, AI Research Infra)
- Apple (Core ML, Siri platform)
- Amazon (AWS ML, Amazon Science)
- Microsoft (Azure ML, MSFT Research)
- OpenAI, Anthropic, Cohere, Mistral (AI-native)

### Tier 2 — Excellent Pay, More Accessible
- Databricks, Confluent, HashiCorp, MongoDB, Elastic
- Stripe, Square, Robinhood, Plaid (fintech)
- Airbnb, Uber, DoorDash, Lyft (platform engineering at scale)
- Snowflake, dbt Labs, Prefect, Astronomer (data tooling companies)

### Tier 3 — Good Pay, Best for First Role
- Series A-C AI startups (need full-stack data/ML/infra people urgently)
- Mid-size tech companies: any company with a serious data platform
- Consulting/contract: Slalom, Thoughtworks, EPAM (good for building breadth fast)

### Job Boards
- LinkedIn (set Easy Apply OFF — apply only to real postings)
- levels.fyi (for salary benchmarking, not job search)
- Glassdoor (research company culture before applying)
- YCombinator jobs board (https://www.ycombinator.com/jobs) — AI startup density is high
- Wellfound (formerly AngelList) — startup-focused

---

## The Application Strategy

### Volume + Quality Balance
- **Apply to 5-10 roles per week.** Not 50. Quality over volume.
- **Customize 3 lines** of your resume summary for each role. Mirror their job description language.
- **Read the job description completely.** Identify the 3 most important requirements. Ensure your resume and cover letter speak to all 3.

### Cover Letter (Short — 4 Sentences Max)
```
I am applying for [Role] at [Company]. I built [specific thing from your capstone 
that is directly relevant to their stack]. I hold [certifications]. 
I would bring [specific value based on their job description].
```

No fluff. No "I have always been passionate about data." Just specifics.

### The Cold Outreach Play
This gets more interviews than job boards.

1. Find the hiring manager or a senior engineer with your target role on LinkedIn
2. Look at their recent posts / articles
3. Send a connection request with a note referencing something they wrote
4. After they accept, message: "I'm exploring [role type] roles and saw your team is working on [X]. I've been building [Y] — specifically interested in [their specific problem]. Would you have 15 minutes to share what your team looks for?"
5. **Do this 5 times per day.**

This is not "can you refer me." This is genuine curiosity about their work. The referral comes naturally if the conversation goes well.

---

## The Interview Process

### Screening Stages (typical)
1. Recruiter screen (30 min) — culture + resume walkthrough
2. Technical phone screen (45-60 min) — one technical topic in depth
3. Technical interview loop (3-5 rounds, 45 min each):
   - Coding: Python, SQL, or system design
   - System design: design a data/ML system at scale
   - ML/domain: model evaluation, MLOps decisions, architecture
   - Behavioral: STAR format stories
4. Offer + negotiation

### System Design: The Highest-Leverage Interview
This is where your capstone pays off most. You built the system — you know every design decision.

**Template for any data/ML system design:**
1. Clarify requirements (scale, latency, freshness, cost)
2. High-level architecture (data ingestion → processing → serving)
3. Data modeling choices (why Iceberg? why Kafka partitioning?)
4. Trade-off discussion (batch vs streaming, exact-once vs at-least-once)
5. Operational concerns (monitoring, failure recovery, scaling)

**Practice:** "Design a real-time recommendation system" | "Design an ML training platform" | "Design a feature store"

### Salary Negotiation (Non-Negotiable)
- **Never give the first number.** "I'm flexible and want to understand the full package."
- When you get an offer: "Thank you. I need a few days to review."
- Counter everything. Even if the offer is good. Worst case: they say no.
- Counter with: "Based on my research on levels.fyi and the scope of this role, I was expecting [X]. Is there flexibility there?"
- Get competing offers. Use them as leverage. Even if you don't want the other job, the offer is real.

---

## Tracking Sheet

| Company | Role | Applied | Recruiter Screen | Tech Screen | Loop | Offer | Notes |
|---------|------|---------|-----------------|-------------|------|-------|-------|
| | | | | | | | |
| | | | | | | | |
| | | | | | | | |

---

## Mindset Rules

1. **Rejection is data.** Every rejection tells you something about the gap between your current skill and what they're looking for. Fill the gap.
2. **One acceptance is enough.** You only need one yes. The nos don't matter.
3. **The capstone is your moat.** Most candidates have no project. You have a production ML platform. You win the project round every time.
4. **First job is a stepping stone.** Take the best offer you get at Month 18. In 18 months from there, with real experience, you'll have your pick of the Tier 1 companies.
5. **Do not stop learning during the job hunt.** Keep building. Keep improving the capstone. Interviewers will ask "what have you been working on lately."
