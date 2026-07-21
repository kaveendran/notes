# Month 10 (Part 2) — Terraform: Infrastructure as Code

**Why:** Every platform engineer is expected to own infrastructure as code. Manual clicking in the AWS console is not repeatable, not reviewable, and not hireable.

---

## Core Terraform Concepts

### How Terraform Works
```
Write HCL → terraform plan (preview changes) → terraform apply (execute changes)
```

Terraform maintains a **state file** that maps your HCL to real infrastructure. This is critical — the state file is the source of truth.

### HCL Fundamentals
```hcl
# Provider: tells Terraform which cloud API to use
provider "aws" {
  region = var.aws_region
}

# Resource: a piece of infrastructure to create/manage
resource "aws_s3_bucket" "ml_artifacts" {
  bucket = "${var.project_name}-ml-artifacts-${var.environment}"
  
  tags = {
    Environment = var.environment
    Project     = var.project_name
  }
}

# Data source: read existing infrastructure (not managed by this code)
data "aws_vpc" "existing" {
  id = var.vpc_id
}

# Variable: parameterize your configuration
variable "environment" {
  type        = string
  description = "Deployment environment (dev, staging, prod)"
  default     = "dev"
}

# Output: expose values after apply (e.g., for use by other modules)
output "bucket_name" {
  value = aws_s3_bucket.ml_artifacts.bucket
}

# Local: intermediate computed values
locals {
  cluster_name = "${var.project_name}-${var.environment}-eks"
}
```

---

## Module Design

Modules are the reusable components of Terraform. Don't write the same VPC code twice.

```
infrastructure/
├── main.tf              # root module: calls child modules
├── variables.tf
├── outputs.tf
├── terraform.tfvars     # variable values (don't commit secrets)
└── modules/
    ├── eks-cluster/     # EKS module
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    ├── kafka/           # MSK or self-hosted Kafka module
    ├── ml-platform/     # ML-specific infra module
    └── observability/   # Prometheus, Grafana, Loki module
```

```hcl
# root main.tf calling modules
module "eks" {
  source       = "./modules/eks-cluster"
  cluster_name = local.cluster_name
  node_groups  = var.node_groups
  environment  = var.environment
}

module "kafka" {
  source      = "./modules/kafka"
  vpc_id      = module.eks.vpc_id
  subnet_ids  = module.eks.private_subnet_ids
}
```

---

## State Management

### Remote State (Required for Production)
Never keep state locally. Use S3 + DynamoDB for AWS:

```hcl
terraform {
  backend "s3" {
    bucket         = "myproject-terraform-state"
    key            = "ml-platform/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-state-lock"  # prevents concurrent applies
    encrypt        = true
  }
}
```

### State Commands to Know
```bash
terraform state list                          # list all managed resources
terraform state show aws_s3_bucket.artifacts  # inspect a resource's state
terraform state mv old.resource new.resource  # rename without recreating
terraform import aws_s3_bucket.existing my-bucket  # import existing resource
terraform taint aws_instance.ml_server        # mark for recreation on next apply
```

---

## What to Build: Your Full ML Platform in Terraform

### The Infrastructure to Define

```hcl
# EKS cluster for Kubernetes
module "eks" {
  source = "terraform-aws-modules/eks/aws"
  
  cluster_name    = local.cluster_name
  cluster_version = "1.30"
  
  node_groups = {
    general = {
      instance_types = ["m5.xlarge"]
      min_size       = 2
      max_size       = 5
      desired_size   = 3
    }
    gpu = {
      instance_types = ["g4dn.xlarge"]  # for model serving
      min_size       = 0
      max_size       = 2
      desired_size   = 1
    }
  }
}

# S3 buckets: raw data, processed data, ML artifacts
resource "aws_s3_bucket" "data_lake" { ... }
resource "aws_s3_bucket" "ml_artifacts" { ... }

# MSK (Managed Streaming for Kafka) or self-hosted on EKS
# RDS PostgreSQL for MLflow metadata
# ElastiCache Redis for Feast online store
# ECR repositories for Docker images
# IAM roles for Kubernetes service accounts (IRSA)
# Route53 + ACM for TLS certificates
```

### CI/CD for Infrastructure
```yaml
# .github/workflows/terraform.yml
name: Terraform Plan
on:
  pull_request:
    paths: ['infrastructure/**']

jobs:
  plan:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - uses: hashicorp/setup-terraform@v3
    - run: terraform init
    - run: terraform validate
    - run: terraform plan -out=tfplan
    - uses: actions/upload-artifact@v4
      with:
        name: tfplan
        path: tfplan
```

**Rule:** `terraform apply` only runs from CI on merge to main. Never from a developer's laptop in production.

---

## Terraform Best Practices

### Always Do
- [ ] Remote state with locking (S3 + DynamoDB)
- [ ] Separate state per environment (dev/staging/prod have different state files)
- [ ] Modules for reusable patterns (VPC, EKS, etc.)
- [ ] `terraform validate` and `terraform fmt` in CI
- [ ] `terraform plan` on every PR, `terraform apply` on merge
- [ ] Tag everything: `Environment`, `Project`, `ManagedBy = "terraform"`
- [ ] Use `terraform-docs` to auto-generate module documentation

### Never Do
- Never commit `terraform.tfvars` with secrets (use AWS Secrets Manager or SSM Parameter Store)
- Never run `terraform apply` manually in production (always via CI)
- Never store state locally for shared infrastructure
- Never use `count` for resources where you need stable identities (use `for_each` instead)

---

## Practice Tasks
- [ ] Write Terraform that creates: S3 bucket + IAM role with S3 access + EC2 instance with the IAM role attached
- [ ] Refactor into a module. Use the module from a root configuration.
- [ ] Set up remote state in S3 + DynamoDB
- [ ] Write GitHub Actions workflow: `terraform plan` on PR, `terraform apply` on merge to main
- [ ] Provision your full ML platform infrastructure (EKS cluster at minimum)
- [ ] Destroy and re-create it with one command. Verify everything comes back cleanly.

---

## Month 10 Exit Milestone

**Your entire ML platform is code.**
- EKS cluster provisioned by Terraform
- S3 buckets, IAM roles, RDS, ElastiCache — all in Terraform
- CI/CD pipeline: PRs get a plan, merges trigger apply
- State stored remotely with locking
- Observability stack deployed via Helm (called from Terraform using the Helm provider)

This is the full Phase 2 completion. You now have:
- Data Engineering layer (Kafka → Spark → Iceberg → dbt)
- ML Engineering layer (LLMs, RAG, fine-tuning, feature stores, monitoring)
- Platform layer (Kubernetes, Helm, operators, observability, Terraform)
- CKA certification

Next: build the capstone that ties it all together.

---

→ [[../../PHASE_3_CAPSTONE/ARCHITECTURE]]
