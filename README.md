# MelodyMatch — MLflow & DagsHub Experiment Tracking

A companion repository for the [MelodyMatch music recommendation project](https://github.com/JacoBeaudry/projet-musical-IA).

This notebook demonstrates connecting MLflow to a DagsHub-hosted tracking environment, creating experiments, and logging model parameters and metrics.

## Contents

- [mlflow_tracking.ipynb](mlflow_tracking.ipynb): setup and connection test for remote experiment tracking.

## Usage

Open the notebook in a Python environment with MLflow, DagsHub and Jupyter installed. Configure your own DagsHub repository and authentication before running the tracking cells.

```bash
python -m pip install mlflow dagshub jupyter
python -m jupyter notebook
```

The connection test records example parameters and a sample similarity metric to verify logging. Those values are demonstration data, not measured recommendation performance.

For the actual recommendation model, evaluation notebooks, Flask API, tests and Docker deployment, see the [main MelodyMatch repository](https://github.com/JacoBeaudry/projet-musical-IA).
