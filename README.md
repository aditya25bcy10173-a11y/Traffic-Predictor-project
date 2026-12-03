# VahanFlow — Bengaluru Traffic Intelligence & Prediction

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,35:1D4ED8,70:7C3AED,100:DB2777&height=190&section=header&text=VahanFlow+%E2%80%94+Traffic+Intelligence&fontSize=34&fontColor=FFFFFF&fontAlignY=38&animation=fadeIn" alt="VahanFlow — Traffic Intelligence banner" width="100%">
</p>

<p align="center">
  <a href="https://github.com/aditya25bcy10173-a11y/Traffic-Predictor-project"><img src="https://img.shields.io/github/stars/aditya25bcy10173-a11y/Traffic-Predictor-project?style=for-the-badge&logo=github&label=STARS&color=F59E0B" alt="GitHub stars"></a>
  <a href="https://github.com/aditya25bcy10173-a11y/Traffic-Predictor-project/fork"><img src="https://img.shields.io/github/forks/aditya25bcy10173-a11y/Traffic-Predictor-project?style=for-the-badge&logo=github&color=0EA5E9" alt="GitHub forks"></a>
  <a href="https://github.com/aditya25bcy10173-a11y/Traffic-Predictor-project/issues"><img src="https://img.shields.io/github/issues/aditya25bcy10173-a11y/Traffic-Predictor-project?style=for-the-badge&color=8B5CF6" alt="Open issues"></a>
</p>


A Streamlit-based traffic operations dashboard combining traffic prediction, incident planning, model insights, and recommendation workflows for a Bengaluru mobility use case.

<p align="center">
  <img src="bengaluru_skyline.png" alt="Bengaluru skyline" width="760">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Streamlit-dashboard-FF4B4B?logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/PyTorch-modeling-EE4C2C?logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/CatBoost-boosting-FFCC00" alt="CatBoost">
  <img src="https://img.shields.io/badge/Plotly-visualization-3F4F75?logo=plotly&logoColor=white" alt="Plotly">
</p>

## Overview

VahanFlow presents a unified interface for exploring traffic conditions and planning responses to mobility events. The application is built with Streamlit and combines a tabular deep-learning model, a CatBoost model artifact, recommendation utilities, Plotly visualizations, and SQLite-backed feedback/recommendation logging.

> **Project note:** This repository includes model artifacts and sample assets. Predictions and operational data should be treated as a project demonstration unless connected to validated, live data sources.

## What is included

- **Traffic intelligence dashboard** with congestion, incident, hotspot, and transit-oriented views.
- **Predictive event planner** that accepts event and location parameters and prepares a tactical action plan.
- **Model experimentation** through training and model-comparison scripts.
- **Recommendation workflow** implemented in `recommender.py`, with feedback and event logging.
- **Interactive visualizations** using Plotly.
- **Multilingual interface elements** and adjustable display preferences in the Streamlit application.
- **Saved artifacts** including a CatBoost model, PyTorch weights, and a preprocessor.

## Architecture

```mermaid
flowchart TD
    U[User] --> UI[Streamlit application: app.py]
    UI --> INPUT[Event and location inputs]
    INPUT --> MODEL[Prediction models]
    MODEL --> CAT[CatBoost artifact]
    MODEL --> TORCH[PyTorch TabularResNet]
    UI --> REC[Recommendation utilities]
    REC --> DB[(SQLite feedback database)]
    MODEL --> VIZ[Plotly charts and metrics]
    REC --> PLAN[Suggested response / action plan]
    VIZ --> UI
    PLAN --> UI
```

## Repository layout

```text
.
├── app.py                         # Streamlit dashboard and workflows
├── model.py                       # PyTorch TabularResNet definition
├── recommender.py                 # Recommendations and SQLite logging
├── train_ensemble.py              # Ensemble training workflow
├── train_neural_boosted.py        # Neural/boosted model training
├── compare_models.py              # Model comparison
├── eda.py                         # Exploratory data analysis
├── retrain_engine.py              # Retraining utilities
├── generate_metrics_plots.py      # Metrics visualizations
├── requirements.txt               # Python dependencies
├── catboost_model.cbm             # Saved CatBoost model
├── model.pth                      # Saved PyTorch weights
├── preprocessor.pkl               # Saved preprocessing artifact
├── deep_learning_architecture.png # Model architecture illustration
├── residuals_plot.png             # Residual diagnostic plot
└── validation_scatter.png         # Validation diagnostic plot
```

## Quick start

### 1. Clone and enter the project

```bash
git clone https://github.com/aditya25bcy10173-a11y/Traffic-Predictor-project.git
cd Traffic-Predictor-project
```

### 2. Create an environment and install dependencies

**Windows PowerShell**
```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 3. Launch the dashboard

```bash
streamlit run app.py
```

Open the local URL printed by Streamlit (normally `http://localhost:8501`).

## Model and evaluation assets

The repository contains `catboost_model.cbm`, `model.pth`, and `preprocessor.pkl`. Diagnostic visuals are available in:

- `deep_learning_architecture.png`
- `residuals_plot.png`
- `validation_scatter.png`

Use the training and comparison scripts to inspect or reproduce model experiments. Do not interpret an image or a stored artifact as a benchmark claim without checking the corresponding evaluation procedure and dataset.

## Development

Useful entry points:

| Task | File |
|---|---|
| Run dashboard | `app.py` |
| Inspect model architecture | `model.py` |
| Explore recommendation logic | `recommender.py` |
| Explore data | `eda.py` |
| Compare models | `compare_models.py` |
| Train ensemble | `train_ensemble.py` |
| Generate metric plots | `generate_metrics_plots.py` |

## Limitations and responsible use

- This is a project/demo dashboard, not an official government service.
- The repository includes local model and data artifacts; confirm data provenance, freshness, and licensing before using them for decisions.
- Traffic forecasts are estimates and should not be used as the sole basis for emergency response, road closures, or public-safety decisions.
- Live feeds and third-party integrations should be configured and validated separately before deployment.

## License

No license file was identified during this README refresh. Unless a license is added, standard copyright restrictions apply.