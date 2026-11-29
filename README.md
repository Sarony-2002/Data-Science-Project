# Intelligent Decision Support for Predictive Smart Irrigation in Jeddah First Industrial City: A Machine Learning Approach

Final course project for a **Data Science** course (`Intelligent-Decision-Support-for-Predictive-Smart-Irrigation-A-Machine-Learning-Approach`).

## Overview

This project builds a predictive regression pipeline to forecast soil **Water Content** from environmental sensor telemetry in **Jeddah First Industrial City**, shifting irrigation from reactive or fixed schedules toward early-warning decision support in an arid climate.

Two regression approaches are evaluated and compared:

- **Linear Regression:** Serves as a linear statistical baseline using `scikit-learn`.
- **Random Forest Regressor:** Ensemble model trained to capture non-linear relationships among soil conductivity, temperature, and water content without assuming strict linearity.

## Dataset & Preprocessing Pipeline

The study uses the *"Soil Quality and Irrigation Indicators for Jeddah First Industrial City"* dataset from the Saudi Open Data Platform (reported as 6,976 sensor observations in the abstract/conclusion and 6,973 environmental observations in the experimental sections):

- **Target & Sensor Features:** Predicts continuous `Water Content` using soil parameters including `Soil Conductivity` (identified as the primary predictor contributing over 90% of prediction accuracy), `Soil Salinity`, `Soil TDS`, `Soil Temperature`, and derived time features (`Month`, `Hour`).
- **Cleaning & Scaling:** Scales raw temperature readings by `0.1`, removes `107` IQR outliers, applies robust scaling to numerical features, and drops non-informative/constant identifier fields (`City`, `Sector`, `Vertical`).
- **Temporal Partitioning:** Uses a chronological **80% train / 20% future test split** rather than random shuffling to prevent data leakage across time-series observations.

## Experimental Results

### Initial Experiment (Full Feature Set & Random Split)

| Model | MAE | RMSE | $R^2$ |
| :--- | :---: | :---: | :---: |
| Linear Regression | `15.83` | `19.33` | `0.931` |
| Random Forest Regressor | `1.98` | `4.71` | `0.996` |

### Feature Selection & Temporal Validation (80/20 Chronological Split)

| Model | MAE | RMSE | $R^2$ |
| :--- | :---: | :---: | :---: |
| Linear Regression | `16.25` | `17.99` / `18.0` | `0.944` |
| **Random Forest Regressor** | **10.64** | **12.97** | **0.971** |

