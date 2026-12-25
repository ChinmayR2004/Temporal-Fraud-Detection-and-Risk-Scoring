# Temporal Fraud Detection and Risk Scoring using Machine Learning

A machine learning project focused on detecting fraudulent financial transactions using temporal features, transaction characteristics, and balance-based indicators.

## Project Highlights

- Dataset: PaySim synthetic financial transactions
- Original dataset: 6.36 million transactions
- Models: Logistic Regression, Random Forest, XGBoost, LightGBM
- Chronological train, validation, and test split
- Threshold optimization using validation data
- Feature importance and SHAP explainability
- Fraud analysis across transaction types and time periods

## Final Test Performance

| Metric | Result |
|---|---:|
| Test transactions | 89,466 |
| Fraud cases | 1,252 |
| Precision | 100.00% |
| Recall | 99.20% |
| F1-score | 99.60% |
| False positives | 0 |
| False negatives | 10 |

Selected threshold: 0.8039.

## Confusion Matrix

![Confusion Matrix](Temporal_Fraud_Detection_Project_Final/images/confusion_matrix.png)

## Feature Importance

![Feature Importance](Temporal_Fraud_Detection_Project_Final/images/feature_importance.png)

## SHAP Analysis

![SHAP Summary](Temporal_Fraud_Detection_Project_Final/images/shap_summary.png)

## Repository Contents

The complete project is available in the `Temporal_Fraud_Detection_Project_Final` folder.

- `notebooks/` — Jupyter notebook
- `images/` — Project visualizations
- `results/` — Model evaluation and analysis CSV files
- `requirements.txt` — Dependencies
- `.gitignore` — Git ignore rules

## Technologies

Python, Pandas, NumPy, Scikit-learn, Random Forest, XGBoost, LightGBM, SHAP, Matplotlib, Seaborn.

## Dataset and Limitations

Dataset: [PaySim on Kaggle](https://www.kaggle.com/datasets/ealaxi/paysim1).

PaySim is a synthetic benchmark. The reported performance does not establish expected performance on real-world financial transaction systems.
