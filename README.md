# DVC – Data Pipeline Versioning & Reproducibility

## Overview

This repository contains a hands-on introduction to **DVC (Data Version Control)** for building reproducible and version-controlled Machine Learning pipelines.

The project demonstrates how to organize ML workflows into independent stages, track data dependencies, manage pipeline parameters, and monitor model performance through metrics and visualizations.

## Objectives

- Understand the role of DVC in Machine Learning workflows.
- Build reproducible data and ML pipelines.
- Track dependencies between pipeline stages.
- Manage experiment parameters using `params.yaml`.
- Track evaluation metrics and visualize model performance.
- Compare pipeline results after parameter modifications.
- Understand how DVC integrates with Git for version control.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Pipeline implementation |
| DVC | Data and pipeline versioning |
| Scikit-learn | Machine Learning model |
| Pandas | Data processing |
| YAML | Pipeline and parameter configuration |
| Git / GitHub | Source code version control |

## Pipeline Architecture

The pipeline is organized into four main stages:

```text
Raw Data
   |
   v
Prepare
   |
   v
Featurize
   |
   v
Train
   |
   v
Evaluate
   |
   v
Metrics & Plots
```

### 1. Data Preparation

- Load and prepare the raw dataset.
- Split the data into training and testing sets.
- Configure random seeds and split parameters.
- Store the prepared data as a DVC-managed output.

### 2. Feature Engineering

- Transform prepared data into numerical features.
- Configure feature extraction parameters.
- Experiment with the number of features and n-gram ranges.

### 3. Model Training

- Train a machine learning classifier.
- Configure model hyperparameters.
- Save the trained model as a pipeline output.

### 4. Model Evaluation

- Evaluate the trained model on the prepared data.
- Collect evaluation metrics.
- Generate visualizations to analyze model performance.

## DVC Features Implemented

### Pipeline Reproducibility

The pipeline is defined in `dvc.yaml`, which describes each stage, its dependencies, parameters, and outputs.

Execute the complete pipeline with:

```bash
dvc repro
```

DVC automatically determines which stages need to be executed based on changes in dependencies and parameters.

### Parameter Management

The `params.yaml` file centralizes pipeline configuration.

Example:

```yaml
prepare:
  seed: 20170428
  split: 0.20

featurize:
  max_features: 1000
  ngrams: 2
```

Parameters can be modified without changing the pipeline implementation.

### Metrics Tracking

Evaluation metrics can be tracked using:

```bash
dvc metrics show
```

Compare metrics between Git revisions with:

```bash
dvc metrics diff
```

### Plots Visualization

DVC supports visualization of evaluation results and model performance:

```bash
dvc plots show
```

Compare plots across revisions:

```bash
dvc plots diff
```

### Experiment and Parameter Comparison

Inspect parameter changes between Git revisions:

```bash
dvc params diff
```

This makes it easier to understand how configuration changes affect model performance.

## Project Structure

```text
tuto-data-pipeline/
│
├── data/
│   ├── data.xml
│   ├── prepared/
│   └── features/
│
├── src/
│   ├── prepare.py
│   ├── featurization.py
│   ├── train.py
│   └── evaluate.py
│
├── dvc.yaml
├── dvc.lock
├── params.yaml
├── model.pkl
├── .gitignore
└── README.md
```

*Note: Generated data and model artifacts may be stored or tracked by DVC rather than committed directly to Git.*

## Installation and Execution

### Prerequisites

- Python 3.10 or later.
- Git.
- DVC.

### 1. Clone the repository

```bash
git clone https://github.com/10967/tuto-data-pipeline.git
cd tuto-data-pipeline
```

### 2. Create a virtual environment

**Windows:**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

### 3. Install dependencies

Install DVC and the Python libraries required by the pipeline:

```bash
python -m pip install dvc
```

If a `requirements.txt` file is available:

```bash
python -m pip install -r requirements.txt
```

### 4. Reproduce the pipeline

```bash
dvc repro
```

### 5. Inspect metrics and plots

```bash
dvc metrics show
dvc plots show
```

### 6. Compare results

After modifying parameters in `params.yaml`, reproduce the pipeline again:

```bash
dvc repro
dvc metrics diff
dvc plots diff
dvc params diff
```

## Key Concepts Learned

- Data Version Control
- Pipeline Orchestration
- Pipeline Reproducibility
- Dependency Management
- Parameter Tracking
- Metrics Tracking
- Performance Visualization
- Git and DVC Integration

## Scope

This repository is an educational implementation developed as part of an introduction to MLOps and data pipeline management. It focuses on the fundamentals of building reproducible Machine Learning workflows using DVC.

---

**Author:** Malak Arhnouch  
**Field:** Data Science & AI Engineering  
**Topic:** MLOps – DVC
