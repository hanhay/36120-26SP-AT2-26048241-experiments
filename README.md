# 36120-26SP-AT2-26048241-experiments

<a target="_blank" href="https://cookiecutter-data-science.drivendata.org/">
    <img src="https://img.shields.io/badge/CCDS-Project%20template-328F97?logo=cookiecutter" />
</a>

This repository contains the experimental machine learning workflows for UTS 36120 Advanced Machine Learning Applications (AMLA), Assignment 2.

The project develops two machine learning services using historical weather data for Sydney, Australia:

1. **Comfort Climate Index (CCI)****:** regression models predicting climate comfort for the next three days.
2. **Weather Hazard Classification (WHC):** multiclass classification predicting the weather hazard category exactly seven days ahead.

Only historical observations prior to 2026 are used for model development. Data from 2026 onward is treated as production-period data.

## Project Objectives

The objective of this project is to develop reproducible machine learning workflows capable of transforming historical meteorological observations into useful short-term weather decision-support indicators.

The project investigates whether engineered weather, seasonal and anomaly-based features can be used to:

- predict future climate comfort;
- identify future weather hazard categories;
- compare linear and nonlinear machine learning approaches;
- investigate the effect of class imbalance on rare weather hazards;
- evaluate model generalisation using chronological hold-out data; and
- produce deployable model artifacts for use through a FastAPI service.

---

# Comfort Climate Index

## Prediction Task

The Comfort Climate Index is a continuous score from **0 to 100**, where higher values represent more comfortable weather conditions.

Three independent regression targets are predicted:

- `CCI_t+1` - CCI one day ahead;
- `CCI_t+2` - CCI two days ahead;
- `CCI_t+3` - CCI three days ahead.

Separate direct forecasting models are trained for each horizon.

## CCI Features

The final feature set contains current meteorological conditions together with engineered seasonal and rainfall features:

- temperature;
- relative humidity;
- cloud cover;
- wind speed;
- month;
- cyclical month encoding;
- rainfall occurrence;
- log-transformed precipitation; and
- monthly humidity anomaly.

Monthly anomaly reference values are estimated from training data only and reused for validation and test observations to prevent temporal leakage.

## CCI Modelling Approach

The main regression experiments included:

1. **Ridge Regression:** regularised linear benchmark.
2. **LightGBM:** nonlinear gradient-boosted tree model.
3. **XGBoost:** alternative boosting implementation used to test whether a different boosting algorithm improved generalisation.

LightGBM was selected as the final CCI model after providing the strongest validation performance across all three forecasting horizons.

## CCI Test Performance

Final LightGBM models were retrained using the combined training and validation data and evaluated once on the chronological held-out test period.

| Forecast Horizon |             MAE |            RMSE |             R² |
| ---------------- | --------------: | --------------: | --------------: |
| t+1              | **6.345** | **8.442** | **0.451** |
| t+2              | **7.264** | **9.697** | **0.276** |
| t+3              | **7.488** | **9.970** | **0.235** |

Performance is strongest at `t+1` and gradually decreases as the forecasting horizon increases, reflecting the decreasing predictive information available from current weather observations.

---

# Weather Hazard Classification

## Prediction Task

The Weather Hazard Classification model predicts the hazard category exactly **seven days ahead**.

The target contains four classes:

| Class | Hazard Level |
| ----: | ------------ |
| `0` | Low          |
| `1` | Moderate     |
| `2` | High         |
| `3` | Extreme      |

The target is highly imbalanced, with High and particularly Extreme conditions occurring much less frequently than Low and Moderate conditions.

## WHC Features

Several feature sets were evaluated.

The final selected feature representation contains:

- temperature;
- precipitation;
- cloud cover;
- wind gusts;
- atmospheric pressure;
- 48-hour pressure change;
- cyclical wind direction;
- cyclical day-of-year features;
- monthly temperature anomaly; and
- monthly pressure anomaly.

A larger temporal feature set containing lagged observations and rolling weather statistics was also investigated to determine whether recent weather history improved seven-day prediction.

## WHC Modelling Approach

The classification experiments included:

1. **Dummy Classifier:** no-skill benchmark.
2. **Logistic Regression:** interpretable linear benchmark.
3. **LightGBM:** nonlinear gradient boosting classifier.
4. **Custom-weight LightGBM:** Optuna experiment jointly tuning model parameters and class weights.

Because the target is strongly imbalanced, **Macro F1** is used as the primary model-selection metric, supported by balanced accuracy, Macro AUPRC and class-specific precision/recall.

The balanced-weight LightGBM model was retained as the final configuration. More aggressive Optuna-tuned custom class weighting increased overall accuracy but reduced Macro F1 and failed to improve High/Extreme hazard detection.

## WHC Test Performance

The final LightGBM model achieved:

| Metric            |      Test Score |
| ----------------- | --------------: |
| Accuracy          |           0.428 |
| Balanced Accuracy |           0.265 |
| Macro AUPRC       |           0.260 |
| Macro Precision   |           0.278 |
| Macro Recall      |           0.265 |
| Macro F1          | **0.258** |

Class-specific performance was:

| Hazard Class | Precision | Recall |    F1 |
| ------------ | --------: | -----: | ----: |
| Low          |     0.493 |  0.478 | 0.486 |
| Moderate     |     0.577 |  0.411 | 0.480 |
| High         |     0.039 |  0.171 | 0.064 |
| Extreme      |     0.000 |  0.000 | 0.000 |

The model provides useful discrimination for routine Low and Moderate conditions but remains substantially less reliable for rare High and Extreme hazards.

The Extreme test class contains only one observation, so its individual test metrics should not be interpreted as a reliable estimate of future Extreme-event performance.

---

## Validation Design

Weather data is time dependent, so random train/test splitting was avoided.

Chronological splits were used:

- **Training:** up to 31 December 2021
- **Validation:** 2022–2023
- **Test:** 2024–2025

Future target dates were also checked against split boundaries. For example, a seven-day WHC target belonging to the validation period cannot be included in the training set.

This prevents future target information from leaking across dataset boundaries.

The test set was reserved for final model evaluation and was not used for model selection or hyperparameter tuning.

---

## Experimental Workflow

The repository contains workflows for:

- data acquisition and cleaning;
- exploratory data analysis;
- target construction;
- temporal data-quality analysis;
- feature engineering;
- feature selection;
- chronological splitting;
- baseline modelling;
- nonlinear modelling;
- Optuna hyperparameter optimisation;
- class-imbalance experiments;
- feature importance analysis;
- partial dependence analysis;
- validation and test evaluation; and
- final model serialization.

---

# Project Organisation

```
├── README.md
├── data
│   ├── external       <- Data from third party sources.
│   ├── interim        <- Intermediate data that has been transformed.
│   ├── processed      <- The final, canonical data sets for modeling.
│   └── raw            <- The original, immutable data dump.
│
├── models             <- Trained and serialized models, model predictions, or model summaries
│
├── notebooks          <- Experimental and modelling notebooks
│
├── pyproject.toml     <- Project configuration file with package metadata for 
│                         36120-26SP-AT2-26048241-experiments and configuration for tools
│
├── references         <- Data dictionaries, manuals, and all other explanatory materials.
│
├── reports            <- Generated analysis as HTML, PDF, LaTeX, etc.
│   ├── figures        <- Generated graphics and figures to be used in reporting
│	│
│	└── 36120-26SP-AT2-project_report.docx        <- Final report
│
├── src                <- Reusable project source code
│
└── uv.lock            <- Locked reproducible environment
```

# Reproducibility

To support reproducibility:

- package versions are locked using `uv.lock`;
- dependencies are recorded in `pyproject.toml`;
- random seeds are specified where applicable;
- training, validation and test datasets are split chronologically;
- learned preprocessing statistics are estimated from training data only;
- Optuna optimisation is performed using validation data rather than the test set; and
- the held-out test period is evaluated only after model selection.

# Limitations

The models are based primarily on historical surface weather observations from Sydney.
Important limitations include:

- predictive signal decreases as the forecast horizon increases;
- seven-day hazard prediction is difficult using current observations alone;
- High and Extreme WHC categories are strongly under-represented;
- Extreme-class performance cannot be estimated reliably from the available sample;
- weather relationships learned for Sydney may not generalise to other geographic regions; and
- model outputs do not replace official forecasts, warnings or emergency information.
  The models should therefore be interpreted as supplementary decision-support tools rather than authoritative weather forecasting systems.

# Deployment

The selected CCI and WHC model artifacts are consumed by a separate FastAPI repository which provides production prediction endpoints.

# Author

**Ha Anh Nguyen | SID: 26048241**
