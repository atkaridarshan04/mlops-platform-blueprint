# 🚀 MLOps Platform Blueprint

<div align="center">

[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Scikit Learn](https://img.shields.io/badge/Scikit_Learn-F7931E?logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![DVC](https://img.shields.io/badge/DVC-13ADC7?logo=dvc&logoColor=white)](https://dvc.org/)
[![MLflow](https://img.shields.io/badge/MLflow-0194E2?logo=mlflow&logoColor=white)](https://mlflow.org/)
[![Argo](https://img.shields.io/badge/Argo-EF7B4D?logo=argo&logoColor=white)](https://argoproj.github.io/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

</div>

A model that predicts house prices in California, and everything needed to train it, version it and serve it on Kubernetes. The model is simple on purpose: this project is about the platform around it.

## 🏗️ How it fits together

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/__assets/architecture-dark.svg">
  <img src="./docs/__assets/architecture.svg" alt="Data is versioned with DVC in S3. A Kubernetes Job or Argo Workflows trains the model and logs it to MLflow. The model registry feeds batch inference, and the model files in S3 feed KServe, which serves predictions." width="100%">
</picture>

- **Every model can be traced back to its data.** MLflow stores the DVC hash of the dataset with each training run.
- **Training and serving share the same code.** The data preparation is [packed inside the model](./docs/codebase/model-packaging.md), so both always treat the input the same way.
- **Serving doesn't depend on MLflow.** KServe loads the model straight from S3, so predictions keep working when MLflow is down.

## 🚀 Start here

Follow [docs/k8s.md](./docs/k8s.md). It starts from zero: the tools, the cluster and the AWS setup, then every step up to a working prediction.

## 📚 Guides

| Do it | Guide |
|---|---|
| Deploy everything, step by step | [k8s.md](./docs/k8s.md) |
| Version the dataset | [dvc.md](./docs/dvc.md) |
| Automate training and promotion | [argo-workflow.md](./docs/argo-workflow.md) |
| Run training or batch inference yourself | [pipelines](./pipelines/README.md) |

| Understand it | Guide |
|---|---|
| Experiments, model versions and aliases | [mlflow.md](./docs/mlflow.md) |
| Why the data preparation is inside the model | [model-packaging.md](./docs/codebase/model-packaging.md) |
| What happens during training | [training.md](./docs/workflows/training.md) |
| What happens during a live prediction | [inference-online.md](./docs/workflows/inference-online.md) |
| What happens during a batch prediction | [inference-batch.md](./docs/workflows/inference-batch.md) |

## 🌿 Branches

Each branch is one stage of the same project.

| Branch | What it shows |
|---|---|
| [`ml-baseline`](https://github.com/atkaridarshan04/mlops-platform-blueprint/tree/ml-baseline) | Exploring the data and choosing a model |
| [`api-baseline`](https://github.com/atkaridarshan04/mlops-platform-blueprint/tree/api-baseline) | Serving the model from an API, with its files on disk |
| `main` | The full platform on Kubernetes |

## 📄 License

[MIT](LICENSE)

<div align="center">

**⭐ Star this repository if you find it helpful!**

</div>
