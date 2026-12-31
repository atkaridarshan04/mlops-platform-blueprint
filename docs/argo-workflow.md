# ⚡ Automate Training with Argo Workflows

One command trains a model, promotes it and writes its address to Git. It replaces steps 5.1 to 6.1 of [k8s.md](./k8s.md).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./__assets/argo-workflow-dark.svg">
  <img src="./__assets/argo-workflow-light.svg" alt="Four steps in order: train, promote, resolve-uri and update-git. The first three use MLflow, the last one writes to Git.">
</picture>

> The workflow ends with a commit. Nothing in this repository applies the changed manifest to the cluster: run `kubectl apply -f k8s/workloads/inference-service.yml`, or let a GitOps tool such as Argo CD watch the repository.

> ⚠️ Every run promotes the model it just trained, even if it is worse than the last one. There is no quality check or approval step yet.

## Prerequisites

- Steps 1 to 4 of [k8s.md](./k8s.md): your own values, the dataset, MLflow with your AWS keys, and KServe
- The [Argo CLI](https://github.com/argoproj/argo-workflows/releases)

## 1. Install Argo Workflows

```bash
kubectl create namespace argo
kubectl apply --server-side -n argo -f https://github.com/argoproj/argo-workflows/releases/latest/download/install.yaml
kubectl get pods -n argo
```

## 2. Allow it to push to your fork

The last step commits to your fork, so it needs a GitHub token. Create a [fine-grained token](https://github.com/settings/personal-access-tokens) for your fork only, with the permission **Contents: Read and write**. Then add it straight to the cluster:

```bash
export GITHUB_TOKEN=<your-token>
kubectl create secret generic github-token --from-literal=token="$GITHUB_TOKEN"
```

[`k8s/security/github-auth.yml`](../k8s/security/github-auth.yml) shows what this secret looks like. Don't put a real token in that file.

## 3. Allow it to run

The workflow runs as the `s3-sa` service account in the `default` namespace. This lets it manage its own pods and pass results between steps:

```bash
kubectl apply -f k8s/security/rbac.yml
```

## 4. Run it

```bash
kubectl apply -f argo/template.yml
argo submit argo/workflow.yml --watch
```

[`argo/template.yml`](../argo/template.yml) contains the four steps, and [`argo/workflow.yml`](../argo/workflow.yml) puts them in order. Apply the template again whenever you change it.

A finished run looks like this:

![A finished workflow with four green steps](./__assets/argo_workflow_sucess.png)

And this is the commit it makes:

![The commit with the new model address](./__assets/git_commit_sucess.png)

Now pull that commit and [deploy the model](./k8s.md#62-apply-it).

## What each step does

| Step | What it does | Passes on |
|---|---|---|
| `train` | Clones your fork, pulls the dataset with DVC, runs `pipelines/train.py`, then asks MLflow for the newest version number | The model version |
| `promote` | Points the `production` alias at that version | |
| `resolve-uri` | Asks MLflow for the [S3 address behind the alias](./mlflow.md#from-alias-to-s3-address) | The S3 address |
| `update-git` | Writes that address to `storageUri` in `k8s/workloads/inference-service.yml`, commits and pushes to `main` | |

The model name `CaliforniaHousingRegressor` is also set in `pipelines/train.py`. To use another name, change it there and in `argo/workflow.yml`.

## When something fails

```bash
argo list
argo get <workflow-name>
argo logs <workflow-name>
argo logs <workflow-name> <pod-name>   # one step only
```

| Step that fails | Usual reason |
|---|---|
| Doesn't start | `argo/template.yml` or `rbac.yml` isn't applied |
| `train` | Empty or wrong AWS keys, or the dataset was never pushed with `dvc push` |
| `promote`, `resolve-uri` | MLflow isn't running in the `mlflow` namespace |
| `update-git` | The token expired, can't write to your fork, or `main` doesn't accept direct pushes |
