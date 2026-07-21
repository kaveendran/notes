# Month 8 — Production MLOps: Serving + Feature Stores + Monitoring

**Why:** MLOps engineers who can run models in production at scale are worth $190K-$280K. Most ML engineers can train models. Very few can run them reliably in production.

---

## Week 5 — Model Serving: vLLM + Triton

### The Serving Problem
A model that runs in a Jupyter notebook is not a product. Production serving requires:
- Low latency (P99 response time, not just average)
- High throughput (requests/second)
- Efficient GPU utilization
- Horizontal scaling
- Health checks and graceful shutdown

### vLLM (LLM-Specific Serving)
- **PagedAttention:** The key innovation. Manages KV cache like OS virtual memory paging. Dramatically increases throughput vs naive serving.
- **Continuous batching:** Dynamically batches requests as they arrive. Much better GPU utilization than static batching.
- **Tensor parallelism:** Splits model across multiple GPUs for models that don't fit on one
- **Quantization support:** INT4, INT8, AWQ, GPTQ for memory reduction

**Key vLLM configs to know:**
```python
from vllm import LLM, SamplingParams

llm = LLM(
    model="mistralai/Mistral-7B-Instruct-v0.2",
    tensor_parallel_size=1,       # GPUs to use
    gpu_memory_utilization=0.90,  # fraction of GPU memory to use
    max_model_len=4096,           # max sequence length
    quantization="awq",           # optional: quantize for memory efficiency
)
```

### Triton Inference Server (Non-LLM Models)
- NVIDIA's production model serving framework
- Supports: PyTorch, TensorFlow, ONNX, TensorRT, Python backends
- **Model repository:** organized directory of model versions and configs
- **Dynamic batching:** batches incoming requests for throughput
- **Performance analyzer:** `perf_analyzer` tool to benchmark latency/throughput tradeoffs
- **Ensemble models:** chain multiple models into a pipeline

### Practice Tasks
- [ ] Deploy your fine-tuned LLM from Month 7 with vLLM
- [ ] Load test it: send 100 concurrent requests, measure P50/P95/P99 latency
- [ ] Compare throughput: vLLM vs naive HuggingFace `pipeline()` — vLLM should be 3-5x faster
- [ ] Deploy a sklearn model with Triton using the Python backend
- [ ] Configure dynamic batching in Triton. Measure throughput improvement.

### Done When
- [ ] vLLM serving your LLM at >10 req/s on a single GPU
- [ ] Understand why PagedAttention is faster than naive KV cache management

---

## Week 6 — Feature Stores: Feast

### Why Feature Stores Exist
Without a feature store:
- Training uses features computed one way; serving computes them differently → training-serving skew
- Features recomputed for every model → wasted effort, inconsistency
- No versioning, no lineage, no point-in-time correctness

A feature store solves all of this.

### Feast Core Concepts
- **Feature:** A measurable property of an entity (e.g., `user.purchase_count_7d`)
- **Entity:** The thing a feature belongs to (user ID, product ID, order ID)
- **Feature View:** A group of related features with a data source and time-to-live
- **Feature Service:** A named collection of features used by a specific model
- **Online store:** Low-latency store for serving (Redis, DynamoDB)
- **Offline store:** Historical store for training (BigQuery, Snowflake, Iceberg)
- **Materialization:** The process of pushing features from offline to online store

### Feast Workflow
```
1. Define feature views (Python code)
2. Apply: feast apply (registers to registry)
3. Materialize: feast materialize (push historical → online store)
4. Training: retrieve historical features with point-in-time correctness
5. Serving: retrieve online features for real-time inference
```

### Practice Tasks
- [ ] Set up Feast locally with file-based offline store + SQLite online store
- [ ] Define 3 feature views for an e-commerce scenario (user features, product features, interaction features)
- [ ] Retrieve historical features for training a recommendation model
- [ ] Materialize features to online store. Retrieve for serving.
- [ ] Integrate with your existing ML pipeline: Airflow materializes features nightly, model training reads from Feast

### Done When
- [ ] Training and serving pipelines both read features from Feast (no training-serving skew possible)
- [ ] Can explain point-in-time correctness and why it prevents data leakage

---

## Week 7 — Model Monitoring: Drift Detection

### Why Monitoring
Models degrade in production. Data distributions shift. Performance drops.
Without monitoring, you don't know until users complain.

### Types of Drift
- **Data drift (covariate shift):** Distribution of input features changes
- **Concept drift:** The relationship between inputs and outputs changes
- **Label drift:** Distribution of ground truth labels changes
- **Prediction drift:** Distribution of model outputs changes (often caught first)

### Evidently AI
The go-to open-source ML monitoring library.

```python
from evidently.report import Report
from evidently.metric_preset import DataDriftPreset, DataQualityPreset

report = Report(metrics=[DataDriftPreset(), DataQualityPreset()])
report.run(reference_data=train_df, current_data=production_df)
report.save_html("drift_report.html")
```

**Key concepts:**
- **Reference dataset:** Your training data distribution (the baseline)
- **Current dataset:** Recent production data
- **Statistical tests:** PSI (Population Stability Index), KS test, chi-square — when to use each
- **Drift threshold:** When to trigger an alert (e.g., PSI > 0.2 = alert, > 0.25 = retrain)

### Alerting + Retraining Triggers
- Expose drift metrics to Prometheus (Evidently has a built-in Prometheus integration)
- Alert in Grafana when drift exceeds threshold
- Airflow DAG: triggered by drift alert → kicks off retraining pipeline

### Practice Tasks
- [ ] Set up Evidently monitoring for your ML model
- [ ] Simulate data drift: modify 20% of input features. Does Evidently catch it?
- [ ] Export drift metrics to Prometheus. Create a Grafana alert.
- [ ] Build an Airflow DAG: check drift daily → if above threshold → trigger retraining

### Done When
- [ ] Have a drift monitoring pipeline that can trigger automated retraining
- [ ] Understand PSI and when to use it vs KS test

---

## Week 8 — ML Pipelines as Code: Kubeflow

### Why Kubeflow Pipelines
- Airflow is a general-purpose scheduler. Kubeflow Pipelines is ML-specific.
- Each pipeline step runs in its own container (isolation, reproducibility)
- Built-in artifact tracking: inputs and outputs are typed and versioned
- Visual pipeline graph in the UI
- Integration with Kubernetes: can request GPUs for training steps

### Core Concepts
```python
from kfp import dsl

@dsl.component(base_image="python:3.11", packages_to_install=["scikit-learn"])
def train_model(data_path: str, model_output: dsl.Output[dsl.Model]):
    # training code here
    pass

@dsl.pipeline(name="Training Pipeline")
def training_pipeline(data_path: str):
    train_task = train_model(data_path=data_path)
    # add more steps...
```

**What to Learn:**
- Component definition: containerized function with typed inputs/outputs
- Pipeline definition: wiring components together
- Artifact passing: how outputs of one step become inputs of the next
- Caching: Kubeflow caches step outputs — skip re-running unchanged steps
- Running on Kubernetes: submitting pipelines, viewing runs in the UI
- Integration with MLflow: log metrics from Kubeflow steps to MLflow

### Practice Tasks
- [ ] Set up Kubeflow Pipelines locally (there's a lightweight version for development)
- [ ] Convert your Month 3 Airflow training DAG to a Kubeflow Pipeline
- [ ] Add input validation, training, evaluation, and conditional registration steps
- [ ] Set up caching: verify that re-running with same inputs skips the training step
- [ ] Add GPU resource request to the training step

### Done When
- [ ] Full training pipeline running in Kubeflow with artifacts tracked
- [ ] Can explain why Kubeflow Pipelines has advantages over plain Airflow for ML workflows

---

## Month 8 Milestone

**Full production ML system:**
- Fine-tuned LLM served via vLLM on Kubernetes
- Traditional model served via Triton
- Feast feature store: offline training + online serving
- Evidently monitoring: drift detected → Grafana alert → Airflow trigger
- Kubeflow Pipeline: end-to-end training, evaluation, conditional registration
- MLflow tracking every experiment

This is production MLOps. Not a tutorial. A real system.

---

## Next: Platform Engineering Deep Dive
→ [[../PLATFORM_ENG/KUBERNETES_ADVANCED]]
