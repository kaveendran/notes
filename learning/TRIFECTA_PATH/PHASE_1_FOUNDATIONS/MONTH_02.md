# Month 2 — Docker + Cloud Fundamentals + Basic ML

**Goal:** Containerize everything, get cloud hands-on, train and serve your first ML model.

---

## Week 1 — Docker Deep Dive

### What to Learn
- Image layers: how caching works, how to write efficient Dockerfiles
- Multi-stage builds: keep final images small (builder → runtime pattern)
- Docker Compose: multi-service apps, networking between containers, volumes
- Named volumes vs bind mounts: when to use each
- Docker networking: bridge, host, overlay network modes
- `.dockerignore` file
- Container health checks
- Docker resource limits: `--memory`, `--cpus`

### Resource
- *Docker Deep Dive* — Nigel Poulton (short, dense, practical)
- Docker official docs: https://docs.docker.com/

### Practice Tasks
- [ ] Write a multi-stage Dockerfile for a Python FastAPI app. Final image under 100MB.
- [ ] Write a Docker Compose file with: FastAPI app + PostgreSQL + Redis. All services talk to each other.
- [ ] Add a health check to your FastAPI container
- [ ] Use a named volume so your PostgreSQL data survives container restarts

### Done When
- [ ] Can explain why multi-stage builds reduce image size
- [ ] Know exactly what happens when two containers are on the same Compose network

---

## Week 2 — AWS Fundamentals

### What to Learn
- Core services: EC2, S3, IAM, VPC, RDS, Lambda basics
- IAM: users, groups, roles, policies — principle of least privilege
- VPC: subnets (public vs private), security groups, NACLs, route tables
- S3: buckets, object storage, bucket policies, presigned URLs, storage classes
- EC2: instance types, key pairs, user data scripts, security groups
- AWS CLI: configure profiles, run commands, scripting with it

### Resource
- AWS Skill Builder free tier: https://skillbuilder.aws/
- AWS free tier account (create one if you don't have it)

### Practice Tasks
- [ ] Launch an EC2 instance (t2.micro), SSH into it, install Docker
- [ ] Create an S3 bucket, upload a file via CLI, generate a presigned URL
- [ ] Create an IAM role with S3 read-only access, attach it to your EC2 instance
- [ ] Set up a VPC with one public and one private subnet

### Done When
- [ ] Can explain what IAM roles are and why they're better than access keys on EC2
- [ ] Deployed something (anything) to AWS manually

---

## Week 3 — Basic Machine Learning

### What to Learn
- The ML workflow: data → features → model → evaluate → iterate
- Linear regression: cost function, gradient descent
- Logistic regression: sigmoid, binary cross-entropy
- Decision trees: splits, information gain, overfitting
- Random forests and gradient boosting (XGBoost/LightGBM): ensemble logic
- Model evaluation: accuracy, precision, recall, F1, ROC-AUC
- Cross-validation: k-fold, stratified
- Feature engineering basics: encoding categoricals, scaling numericals, handling nulls
- sklearn pipeline API: `Pipeline`, `ColumnTransformer`

### Resource
- *Hands-On Machine Learning with Scikit-Learn, Keras & TensorFlow* — Aurélien Géron (Ch. 1-6)

### Practice Tasks
- [ ] Train a classifier on the Titanic dataset (Kaggle). Get above 80% accuracy.
- [ ] Use sklearn `Pipeline` to chain preprocessing + model. No data leakage.
- [ ] Try 3 different models, compare them with cross-validation
- [ ] Plot a confusion matrix and ROC curve for your best model

### Done When
- [ ] Can explain bias-variance tradeoff
- [ ] Know what data leakage is and why a pipeline prevents it

---

## Week 4 — Integration: Containerized ML Model

### Build This
A Docker container that serves a trained sklearn model via FastAPI, deployed to EC2.

**Steps:**
1. Train a model on any dataset, save it with `joblib` or `pickle`
2. Write a FastAPI app with a `/predict` endpoint that loads the model and returns predictions
3. Write a multi-stage Dockerfile for the FastAPI app
4. Write a Docker Compose with the FastAPI service + a simple health check
5. Push the image to Amazon ECR (Elastic Container Registry)
6. Pull and run it on your EC2 instance
7. Call the API from your local machine using `curl`

### Practice Tasks
- [ ] FastAPI app serving sklearn model: working locally
- [ ] Docker image built, under 200MB
- [ ] Image pushed to ECR
- [ ] Running on EC2 and reachable from internet (security group allows port)
- [ ] Called the endpoint from `curl` and got a prediction back

### Done When
- [ ] The above is fully working end-to-end
- [ ] Can explain every step when asked in an interview

---

## Month 2 Exit Milestone

**A sklearn model served via FastAPI in Docker, running on an EC2 instance, callable from the internet.**

Write a README explaining: what the model does, how to build the image, how to run it, how to call the API. This is your first portfolio piece.
