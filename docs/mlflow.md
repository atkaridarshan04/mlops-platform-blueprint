# MLflow Architecture & Usage

This document describes how **MLflow is deployed, used, and integrated** within the platform, including experiment tracking, model registry, artifact storage, and its interaction with Kubernetes, DVC, and KServe.

MLflow acts strictly as the **control plane** for metadata, governance, and lineage.
It is **not** used at inference runtime.



## 1. MLflow Deployment Architecture

### In-Cluster MLflow

MLflow runs **inside the Kubernetes cluster** with the following configuration:

- **Deployment model**: Kubernetes Deployment
- **Image**: Custom-built MLflow image
- **Backend store**: In-cluster PostgreSQL, without permanent storage: if its pod is replaced, runs, versions and aliases are lost
- **Artifact store**: Amazon S3
- **Service endpoint**:

  ```bash
  MLFLOW_TRACKING_URI=http://mlflow.mlflow.svc.cluster.local:5000
  ```

Training jobs and the Argo workflow reach MLflow at this address, inside the cluster.

---

### Why a Custom MLflow Image

The official `mlflow:v3.8.0` image contains only MLflow itself. This setup also needs:

* **boto3 / botocore**
  To store model files in S3
* **psycopg2**
  To connect to PostgreSQL

[`Dockerfile.mlflow`](../Dockerfile.mlflow) adds them. From v3.9.0 on, MLflow also publishes a `-full` image that already includes them.

---

### Current vs Future State

| Component     | Current State          | Future State             |
| ------------- | ---------------------- | ------------------------ |
| Backend DB    | In-cluster PostgreSQL  | Amazon RDS               |
| Artifact Auth | Static AWS credentials | IRSA / workload identity |
| Access        | Cluster-local          | Ingress + auth           |


## 2. MLflow Experiment Tracking

### Purpose and Role

MLflow serves as the **control plane for ML metadata**, enabling:

* Experiment comparison
* Performance tracking over time
* Reproducibility
* Lineage across code, data, and models

**Important**:
MLflow UI and APIs are **not used by inference runtimes**.

---

### Experiment Structure

All training runs are logged under a single experiment:

```
california_housing_price
```

Each Kubernetes training job execution maps to **one MLflow run**.

---

### What Gets Logged Per Run

#### Parameters

* Model hyperparameters:

  * `max_depth`
  * `learning_rate`
  * `max_iter`
  * `random_state`

---

#### Metrics and Performance

* Training metrics (RMSE, R²)
* Test metrics (RMSE, R²)

---

#### Dataset Lineage

* Dataset logged via **MLflow dataset tracking**
* **DVC dataset hash** stored as MLflow tag
* **Path of the data file** recorded

So each model can be traced back to the **exact dataset version** it was trained on.

![A training run in MLflow](./__assets/mlflow-experiment.png)

---

### Source Code Preservation (Critical)

To prevent training–serving skew, all inference-related code is packaged with the model:

* Entire `src/` directory included using `code_paths`
* Preprocessing and feature engineering preserved

This ensures:

* Identical code in training and inference
* The model works without a copy of this repository

---

### Artifacts

Each run logs:

* Unified PyFunc model
* MLflow metadata and signatures
* Bundled source code
* Environment specifications

![The files saved with a run](./__assets/mlflow-artifacts.png)



## 3. Model Registry & Artifact Storage

### Architecture Overview

The system enforces a strict separation of concerns:

* **MLflow Model Registry**
  Versioning, aliases, governance
* **Amazon S3**
  Immutable model artifacts
* **KServe**
  Online inference and serving

Inference runtimes **never talk to MLflow directly**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./__assets/mlflow-to-kserve-dark.svg">
  <img src="./__assets/mlflow-to-kserve-light.svg" alt="At deploy time the production label in MLflow is turned into an S3 address. When the service runs, KServe loads the model from S3 and never calls MLflow.">
</picture>

---

### Registered Model

All trained models are registered under a single logical name:

```
CaliforniaHousingRegressor
```

![The registered model and its versions](./__assets/mlflow-model-version.png)

---

### Model Aliases

The `production` alias marks the model version that should be in use.

Training flow:

1. Training job logs a new model version
2. Artifacts are stored in S3
3. The `promote` step of the [Argo workflow](./argo-workflow.md) updates the alias, or you do it by hand in the manual approach

> Alias updates are a separate step from training, so an approval can be added between them later.

---

### From Alias to S3 Address

An alias such as `production` is only a name inside MLflow. KServe doesn't know MLflow, so it needs the real address of the model files in S3. That address is looked up once, when you deploy:

```python
mv = client.get_model_version_by_alias("CaliforniaHousingRegressor", "production")
uri = client.get_model_version_download_uri("CaliforniaHousingRegressor", mv.version)
# s3://<your-mlflow-bucket>/1/models/m-<id>/artifacts
```

The result goes into `storageUri` in [`k8s/workloads/inference-service.yml`](../k8s/workloads/inference-service.yml). The [Argo workflow](./argo-workflow.md) does this by itself. By hand, use `scripts/resolve_model_artifact_uri.py` as shown in [k8s.md](./k8s.md#61-set-the-model-address).

So moving the alias doesn't change the running service. It changes when the new address is applied.

Batch inference is different: it talks to MLflow, so it can use the alias directly:

```python
model = mlflow.pyfunc.load_model("models:/CaliforniaHousingRegressor@production")
```


## 4. Access Patterns

### Training Jobs (In-Cluster)

```bash
MLFLOW_TRACKING_URI=http://mlflow.mlflow.svc.cluster.local:5000
```

Used by Kubernetes training jobs and promotion utilities.

---

### MLflow UI

```bash
http://localhost:5000
```

Accessed via port-forwarding during development.

> Ingress and authentication can be added later.
