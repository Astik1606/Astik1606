# Astemir Kishev

**ML Engineer | Python, Machine Learning, Time Series, Model Serving**

I build end-to-end machine learning projects: data preparation, feature engineering, time-aware model evaluation, reproducible training pipelines, and inference APIs. My work covers tabular data, imbalanced classification, and time-series forecasting.

## Featured projects

### [Bike Demand Forecasting API](https://github.com/Astik1606/BikeDemandForecast)

Hourly demand forecasting with causal lag and rolling features, chronological validation, a seasonal-naive baseline, LightGBM, and recursive FastAPI inference.

- Test MAE: **20.20**, compared with **63.27** for the seasonal baseline
- Test RMSE: **30.87**, compared with **109.60** for the baseline
- Includes data-quality handling, leakage tests, Docker, and reproducible metrics

### [Credit Default Prediction and Training Pipeline](https://github.com/Astik1606/BankML)

Credit-risk classification using payment histories from 3 million clients. Dask-based aggregation, payment-sequence features, and an ensemble of three LightGBM models.

- Hold-out test ROC-AUC: **0.7272**
- Configurable training CLI, model artifacts, optional MLflow tracking, and tests
- Python, Dask, LightGBM, pandas, scikit-learn

### [Website Conversion Prediction API](https://github.com/Astik1606/SberAutopodpiska)

Target-action prediction for website visits, from exploratory analysis and model comparison to a FastAPI inference service.

- XGBoost test ROC-AUC: **0.7123**
- Typed request validation, health check, API tests, and Dockerfile
- Python, XGBoost, scikit-learn, FastAPI, Docker, pytest

### [ML Drift Monitor](https://github.com/Astik1606/MLDriftMonitor) — in progress

Lightweight input-data drift monitoring for tabular ML. Compares reference and current datasets, calculates numeric and categorical PSI, and reports missing-value drift.

- Python API and CLI with JSON reports and `stable / warning / alert` statuses
- Reproducible example data and seven automated tests
- Next: visual reports, FastAPI integration, Prometheus metrics, and Docker

## Technical toolkit

- **Machine learning:** scikit-learn, XGBoost, LightGBM, feature engineering, imbalanced classification, time-series forecasting, chronological validation
- **Data:** Python, pandas, NumPy, Dask, PyArrow, Jupyter
- **Serving and engineering:** FastAPI, Pydantic, Joblib, Docker, MLflow, pytest, Ruff, Git

## Current focus

- Forecast intervals, backtesting, and model monitoring
- Data drift detection and production data-quality checks
- Probability calibration and decision-threshold evaluation

Open to **ML Engineer** opportunities. Project documentation, metrics, and reproducible code are available in the repositories above.
