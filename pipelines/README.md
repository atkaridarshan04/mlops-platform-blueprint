# Pipelines

The two scripts you can run: training and batch inference. They only connect the steps. The logic lives in `src/`:

```text
src/
├── preprocessing/  # split, fill missing values, encode, add features
├── models/         # train and evaluate the model
└── inference/      # the packaged model: preprocessing + prediction
```

On the platform, training runs [inside the cluster](../docs/k8s.md). To run a pipeline on your own machine, set it up first.

## Setup

Follow [k8s.md](../docs/k8s.md) up to and including step 3 first. You then have Python 3.10, MLflow running, and your AWS keys in the terminal. Run everything from the project root:

```bash
pip install -r requirements.txt "dvc[s3]"

# keep this running in another terminal
kubectl port-forward svc/mlflow 5000:5000 -n mlflow

export MLFLOW_TRACKING_URI=http://localhost:5000
```

## Training

```bash
dvc pull data/raw/housing.csv
export DATA_URI=data/raw/housing.csv
python -m pipelines.train
```

`DATA_URI` is required: the script stops without it.

**Result:** an MLflow run with parameters, metrics and the dataset hash, and a new version of `CaliforniaHousingRegressor` with its files in S3. The new version isn't in production until it gets the `production` alias.

## Batch inference

It loads the model with the `production` alias, so [assign that alias](../docs/k8s.md#52-assign-the-production-alias) first. It reads `data/inference/sample_input.csv`, which you create from the dataset:

```bash
dvc pull data/raw/housing.csv
python data/inference/generate_sample.py
python -m pipelines.inference
```

**Result:** the predictions, in `outputs/batch_run_001.json`. Each run replaces that file.
