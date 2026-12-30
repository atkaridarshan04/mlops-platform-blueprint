# Pipelines — Execution Entry Points

This directory contains **executable entry points** that orchestrate
training and batch inference using reusable logic from `src/`.

Pipelines are responsible for:
- wiring components together
- managing data flow
- producing artifacts and outputs



## 🚀 Available Pipelines

### Training Pipeline

```bash
python -m pipelines.train
````

**What it does**

* Loads raw dataset
* Applies preprocessing and feature engineering
* Trains the selected model
* Evaluates performance
* Logs the run to MLflow and registers a new model version

**Outputs**

* An MLflow run with parameters, metrics and the dataset hash
* A new version of `CaliforniaHousingRegressor`, with its files in S3

---

### Batch Inference Pipeline

```bash
python -m pipelines.inference
```

**What it does**

* Loads the model with the `production` alias from MLflow
* Reads `data/inference/sample_input.csv`
* Runs predictions, with the preprocessing inside the model
* Writes the results

**Outputs**

```
outputs/batch_run_001.json
```


## 🧠 Notes

* Pipelines do not contain ML logic themselves
* All reusable logic lives in `src/`
* Pipelines are deterministic and CI-friendly
