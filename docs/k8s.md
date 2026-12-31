# ☸️ Deploy the Platform on Kubernetes

This guide starts from zero and ends with a working prediction: MLflow, a trained model, and KServe serving it. Follow the steps in order.

| Step | What you get |
|---|---|
| [Before you start](#before-you-start) | The tools, a cluster, two S3 buckets and your own copy of the code |
| [1. Change these values first](#1-change-these-values-first) | The project points at your fork and your buckets |
| [2. Push the dataset](#2-push-the-dataset) | The data is in S3 |
| [3. Deploy MLflow](#3-deploy-mlflow) | A place to record runs and models |
| [4. Install KServe](#4-install-kserve) | The cluster can serve models |
| [5. Train and promote a model](#5-train-and-promote-a-model) | A model version marked as `production` |
| [6. Deploy the model](#6-deploy-the-model) | A running prediction service |
| [7. Test a prediction](#7-test-a-prediction) | An answer from your model |
| [8. Clean up](#8-clean-up) | Nothing left running or costing money |

## Before you start

### Tools

Install these first:

| Tool | Used for |
|---|---|
| [Git](https://git-scm.com/downloads) and a [GitHub](https://github.com/signup) account | Your own copy of the code |
| [Python 3.10](https://www.python.org/downloads/) | DVC and the helper scripts |
| [Docker](https://docs.docker.com/get-started/get-docker/) and [kind](https://kind.sigs.k8s.io/docs/user/quick-start/#installation) | A Kubernetes cluster on your own machine |
| [kubectl](https://kubernetes.io/docs/tasks/tools/) and [Helm](https://helm.sh/docs/intro/install/) | Installing things on the cluster |
| [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) and an [AWS account](https://aws.amazon.com/free/) | The S3 buckets. S3 can cost a little money |

### Your own copy of the code

Training downloads the code from GitHub inside the cluster, so your settings have to be in your own fork. [Fork this repository](https://github.com/atkaridarshan04/mlops-platform-blueprint/fork), then clone your fork:

```bash
export GITHUB_USER=<your-github-name>

git clone https://github.com/$GITHUB_USER/mlops-platform-blueprint.git
cd mlops-platform-blueprint

python3.10 -m venv venv
source venv/bin/activate
pip install mlflow "dvc[s3]"
```

Run everything in this guide from this folder. Stay in this terminal until step 3.4, because the steps up to there use the values you `export` here.

### A cluster

```bash
kind create cluster
kubectl get nodes
```

Any other cluster works too, as long as its nodes are `amd64` (Intel or AMD). The images used here aren't built for ARM, so a local cluster on an Apple Silicon Mac can't run them. Use a cloud cluster with `amd64` nodes there.

The image that serves the model is a download of almost 5 GB, so leave enough disk space.

### Two S3 buckets

One bucket holds the dataset, the other the trained models. Bucket names are unique worldwide, so choose your own. Run `aws configure` first if you have never used the AWS CLI.

```bash
export AWS_REGION=ap-south-1
export DATA_BUCKET=<your-data-bucket>
export MODEL_BUCKET=<your-model-bucket>

aws s3 mb s3://$DATA_BUCKET --region $AWS_REGION
aws s3 mb s3://$MODEL_BUCKET --region $AWS_REGION
```

### An AWS key for the platform

This creates a separate user that can only use these two buckets:

```bash
aws iam create-user --user-name mlops-blueprint

aws iam put-user-policy --user-name mlops-blueprint --policy-name s3-buckets --policy-document "{
  \"Version\": \"2012-10-17\",
  \"Statement\": [
    {
      \"Effect\": \"Allow\",
      \"Action\": [\"s3:ListBucket\", \"s3:GetBucketLocation\"],
      \"Resource\": [\"arn:aws:s3:::$DATA_BUCKET\", \"arn:aws:s3:::$MODEL_BUCKET\"]
    },
    {
      \"Effect\": \"Allow\",
      \"Action\": [\"s3:GetObject\", \"s3:PutObject\", \"s3:DeleteObject\", \"s3:AbortMultipartUpload\"],
      \"Resource\": [\"arn:aws:s3:::$DATA_BUCKET/*\", \"arn:aws:s3:::$MODEL_BUCKET/*\"]
    }
  ]
}"

aws iam create-access-key --user-name mlops-blueprint
```

The last command prints an `AccessKeyId` and a `SecretAccessKey`. The secret is shown only once. Put both in your terminal:

```bash
export AWS_ACCESS_KEY_ID=<AccessKeyId>
export AWS_SECRET_ACCESS_KEY=<SecretAccessKey>
```

> ⚠️ Never put these keys in a file in the repository. Step 3 adds them straight to the cluster.

## 1. Change these values first

The files contain the names from the original setup. These commands replace them with yours:

```bash
# the dataset bucket, in .dvc/config
dvc remote modify housing-data-s3 url s3://$DATA_BUCKET

# the model bucket
perl -pi -e "s|mlflow-artifact-store-123-da|$MODEL_BUCKET|" k8s/mlflow/mlflow.yml

# the repository that training clones
perl -pi -e "s|atkaridarshan04/ml-from-scratch-to-prod|$GITHUB_USER/mlops-platform-blueprint|; s|cd ml-from-scratch-to-prod|cd mlops-platform-blueprint|" k8s/workloads/training-job.yml argo/workflow.yml

# the AWS region
perl -pi -e "s|ap-south-1|$AWS_REGION|g" k8s/security/s3-auth.yml k8s/workloads/inference-service.yml
```

Check the result with `git diff`, then push it to your fork:

```bash
git commit -am "chore: use my own buckets and fork"
git push
```

## 2. Push the dataset

Download the [California housing dataset](https://www.kaggle.com/datasets/camnugent/california-housing-prices) from Kaggle (you need a free account), unzip it and save it as `data/raw/housing.csv`. Then upload it to your bucket:

```bash
dvc add data/raw/housing.csv
dvc push
```

If `git status` now shows a change in `data/raw/housing.csv.dvc`, commit and push it:

```bash
git commit -am "data: use my copy of the dataset"
git push
```

See [dvc.md](./dvc.md) for how this works.

## 3. Deploy MLflow

MLflow runs in the cluster. It keeps its records in PostgreSQL and the model files in S3.

### 3.1 Create the namespace and the database

```bash
kubectl create namespace mlflow
kubectl apply -f k8s/mlflow/postgres.yml
```

> ⚠️ This database has no permanent storage (`emptyDir`). If its pod is replaced, all runs, model versions and aliases are gone, while the model files stay in S3. That is fine for trying things out. For real use, give it a persistent volume or use a managed database such as Amazon RDS.

### 3.2 Add your AWS keys

MLflow runs in the `mlflow` namespace, and training and serving run in `default`, so both need the keys. This reads them from your terminal, so they never end up in a file:

```bash
for ns in mlflow default; do
  kubectl apply -n $ns -f k8s/security/s3-auth.yml
  kubectl patch secret s3creds -n $ns --type merge \
    -p "{\"stringData\":{\"AWS_ACCESS_KEY_ID\":\"$AWS_ACCESS_KEY_ID\",\"AWS_SECRET_ACCESS_KEY\":\"$AWS_SECRET_ACCESS_KEY\"}}"
done
```

Applying `s3-auth.yml` again empties the keys, so always run both commands together.

### 3.3 Deploy the server

```bash
kubectl apply -f k8s/mlflow/mlflow.yml
kubectl wait --for=condition=Available deployment --all -n mlflow --timeout=300s
```

### 3.4 Open the UI

```bash
kubectl port-forward svc/mlflow 5000:5000 -n mlflow
```

Open [http://localhost:5000](http://localhost:5000). Keep this running and open a second terminal for the next steps, in the same folder.

## 4. Install KServe

KServe needs cert-manager:

```bash
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/latest/download/cert-manager.yaml
kubectl wait --for=condition=Available deployment --all -n cert-manager --timeout=300s
```

Then install KServe itself:

```bash
kubectl create namespace kserve

helm install kserve-crd oci://ghcr.io/kserve/charts/kserve-crd \
  --version v0.16.0 \
  -n kserve \
  --wait

helm install kserve oci://ghcr.io/kserve/charts/kserve \
  --version v0.16.0 \
  -n kserve \
  --set kserve.controller.deploymentMode=RawDeployment \
  --wait
```

> **With Helm 4**, the last command ends with a `failed calling webhook` error, because Helm 4 creates some KServe objects before KServe is running. Wait for KServe to start, then install it again (`helm version` shows which one you have):
>
> ```bash
> kubectl rollout status deployment/kserve-controller-manager -n kserve --timeout=300s
>
> helm upgrade --install kserve oci://ghcr.io/kserve/charts/kserve \
>   --version v0.16.0 \
>   -n kserve \
>   --set kserve.controller.deploymentMode=RawDeployment
> ```

Check that the runtime for this model is there:

```bash
kubectl get clusterservingruntime kserve-mlserver
```

## 5. Train and promote a model

There are two ways. Both end with a model version that has the `production` alias.

- **Automated:** follow [argo-workflow.md](./argo-workflow.md). It trains, promotes and writes the new model address to Git. Then pull that commit and continue with [step 6.2](#62-apply-it).
- **By hand:** follow the steps below. Good for learning what the automation does.

### 5.1 Run the training job

```bash
kubectl apply -f k8s/workloads/training-job.yml
kubectl logs -f job/housing-training-job
```

The job clones your fork, pulls the dataset, trains the model and registers a new version in MLflow. [training.md](./workflows/training.md) explains each part. To train again, delete the old job first:

```bash
kubectl delete job housing-training-job
```

When it is done, the MLflow UI shows a new run, and the model files are in your bucket:

![The model files in the S3 bucket](./__assets/artifact-s3.png)

### 5.2 Assign the production alias

In the MLflow UI, open **Models**, select the new version and add the alias `production`:

![Adding the production alias in MLflow](./__assets/mlflow-model-alias.png)

## 6. Deploy the model

### 6.1 Set the model address

KServe can't read MLflow aliases, so it needs the [S3 address behind the alias](./mlflow.md#from-alias-to-s3-address). Look it up, with the port-forward from step 3.4 still running:

```bash
source venv/bin/activate
export MLFLOW_TRACKING_URI=http://localhost:5000
python scripts/resolve_model_artifact_uri.py
```

```text
Resolved artifact URI: s3://<your-mlflow-bucket>/1/models/m-<id>/artifacts
```

Put that address in `storageUri` in [`k8s/workloads/inference-service.yml`](../k8s/workloads/inference-service.yml). The Argo workflow does this step for you.

### 6.2 Apply it

```bash
kubectl apply -f k8s/workloads/inference-service.yml
kubectl get inferenceservice housing-model -w
```

Wait until `READY` is `True`. The first time takes a while, because of the large image. Stop watching with `Ctrl+C`.

![The running prediction service](./__assets/k-get-all.png)

## 7. Test a prediction

```bash
kubectl port-forward svc/housing-model-predictor 8000:80
```

Keep it running. In another terminal, send one house:

```bash
curl -X POST http://127.0.0.1:8000/v2/models/housing-model/infer \
  -H "Content-Type: application/json" \
  -d '{
    "inputs": [
      { "name": "longitude", "shape": [1], "datatype": "FP64", "data": [-122.23] },
      { "name": "latitude", "shape": [1], "datatype": "FP64", "data": [37.88] },
      { "name": "housing_median_age", "shape": [1], "datatype": "FP64", "data": [41] },
      { "name": "total_rooms", "shape": [1], "datatype": "FP64", "data": [880] },
      { "name": "total_bedrooms", "shape": [1], "datatype": "FP64", "data": [129] },
      { "name": "population", "shape": [1], "datatype": "FP64", "data": [322] },
      { "name": "households", "shape": [1], "datatype": "FP64", "data": [126] },
      { "name": "median_income", "shape": [1], "datatype": "FP64", "data": [8.3252] },
      { "name": "ocean_proximity", "shape": [1], "datatype": "BYTES", "data": ["NEAR BAY"] }
    ]
  }'
```

The predicted house value, in dollars, is under `data` in the answer. Your number will be different:

```json
"outputs": [{ "name": "output-1", "shape": [1, 1], "datatype": "FP64", "data": [309640.37] }]
```

[inference-online.md](./workflows/inference-online.md) explains what happens in between.

## 8. Clean up

This deletes the cluster, the buckets with everything in them, and the AWS user. It can't be undone.

Run it in a terminal where `DATA_BUCKET` and `MODEL_BUCKET` are set. The first line switches from the platform's key back to your own AWS login, because the platform's key isn't allowed to delete these.

```bash
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY

kind delete cluster

aws s3 rb s3://$DATA_BUCKET --force
aws s3 rb s3://$MODEL_BUCKET --force

aws iam list-access-keys --user-name mlops-blueprint
aws iam delete-access-key --user-name mlops-blueprint --access-key-id <AccessKeyId>
aws iam delete-user-policy --user-name mlops-blueprint --policy-name s3-buckets
aws iam delete-user --user-name mlops-blueprint
```
