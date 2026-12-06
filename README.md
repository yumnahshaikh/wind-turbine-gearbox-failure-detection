# Wind Turbine Gearbox Failure Detection

## Project Overview
This project focuses on detecting gearbox failures in wind turbines using Machine Learning classification algorithms. The goal is to identify potential gearbox failures based on operational sensor readings and support predictive maintenance.

## Dataset
- **Total Records:** 131,760
- **Total Original Features:** 35
- **Number of Turbines:** 15
- **Recording Interval:** Every 10 minutes
- **Duration:** 61 days
- **Cleaned Dataset:** 131,760 records and 8 columns

## Input Features
The following five features were selected:
- Gearbox Oil Temperature
- Oil Pressure
- Rotor Speed
- Generator Temperature
- Vibration Level

## Target Variable
`gearbox_health_label`

- `0` – Normal / Safe
- `1` – Critical Gearbox Failure Risk

## Data Preprocessing
- Data inspection and cleaning
- Handling missing values
- Duplicate checking
- Feature selection
- Preparation of the cleaned dataset for model training

## Machine Learning Models
Three classification algorithms were implemented and evaluated:

1. Logistic Regression
2. Decision Tree
3. Random Forest

## Model Performance

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Random Forest | 98.52% | 84.25% | 62.20% | 0.7156 |
| Decision Tree | 97.72% | 61.86% | 62.33% | 0.6209 |
| Logistic Regression | 93.69% | 29.95% | 82.43% | 0.4394 |

## Key Findings
- Random Forest achieved the highest accuracy and F1-score.
- Logistic Regression achieved the highest recall.
- Vibration was the most important feature across all three models.
- The dataset is imbalanced, so accuracy alone is not sufficient for evaluating model performance.

## Repository Structure

```text
Wind-Turbine-Gearbox-Failure-Detection/
│
├── data/
│   └── wind_turbine_cleaned.csv
│
├── notebooks/
│   ├── decision_tree.ipynb
│   ├── logistic_regression.ipynb
│   └── random_forest.ipynb
│
├── reports/
│   └── Wind_Turbine_Project_Report.pdf
│
└── README.md
```

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- GitHub

## Limitations
- Random train-test splitting may produce optimistic results for time-series data.
- Median imputation was performed before train-test splitting.
- The models perform failure classification rather than future failure forecasting.
- Further validation and deployment are required for real-world use.

## Conclusion
This project demonstrates how Machine Learning classification algorithms can be used for wind turbine gearbox health monitoring. Random Forest delivered the strongest overall performance, while Logistic Regression identified a higher proportion of actual failure cases.

The project provides a foundation for further development of predictive maintenance solutions.

---

**Project:** Wind Turbine Gearbox Failure Detection  
**Date:** 15 October 2026
