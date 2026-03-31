# Injury Prediction

## Overview

Injury Prediction is a player-level forecasting project for the top five football leagues from 2020 to 2025. The repository builds a data pipeline that combines injury history, appearance data, player information, and related football datasets to predict time-loss injuries in the next 30 days.

## Problem

The project aims to turn multiple raw football datasets into a reproducible player-week panel that can be audited, modeled, and inspected through both notebooks and lightweight UIs.

## Approach

- Load and standardize raw CSV-based football datasets
- Resolve player identities across sources
- Build panel data and rolling features
- Construct injury labels and injury-history features
- Train baseline models and export evaluation artifacts
- Inspect outputs through Streamlit and an optional React-based model studio

## Repo Structure

- `src/` - core data loading, preprocessing, feature engineering, entity resolution, and modeling code
- `make_panel.py`, `train_model.py`, `quick_eval.py`, `audit_eval.py` - main pipeline and evaluation entry scripts
- `ui/app.py` - Streamlit inspection interface
- `model-studio/` - optional React frontend for local exploration
- `docs/` - data model, architecture, and workflow documentation
- `notebooks/` - exploratory notebooks
- `reports/` - generated artifacts and figures
- `data/` - raw, interim, and processed data directories

## How to Run or Reproduce

1. Create a virtual environment and install the Python dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

2. For the dashboard and inspection tools, also install:

```bash
pip install -r requirements-ui.txt
```

3. Place the required Kaggle datasets under `data/raw/`.
4. Build the panel and train the model:

```bash
python make_panel.py
python train_model.py --panel data/processed/panel.parquet
```

5. Optional local interfaces:

```bash
streamlit run ui/app.py
cd model-studio && npm ci && npm run dev
```

## Limitations

- Raw datasets are not committed, so reproduction depends on local dataset setup.
- Some helper notes reference download automation, but the repository is primarily organized around manually prepared local data in `data/raw/`.
- Evaluation quality depends on the completeness of the local source datasets and panel build outputs.
