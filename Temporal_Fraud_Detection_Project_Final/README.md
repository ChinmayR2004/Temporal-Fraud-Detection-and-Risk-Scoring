# Temporal Fraud Detection and Risk Scoring using Machine Learning

## Overview
A machine learning project for detecting fraudulent financial transactions using temporal and transaction-level features.

## Dataset
- PaySim synthetic mobile money transaction dataset
- 6,362,620 transactions
- 8,213 fraudulent transactions
- Fraud prevalence: 0.129%
- Source: https://www.kaggle.com/datasets/ealaxi/paysim1

## Methodology
- Exploratory data analysis
- Feature engineering using transaction amounts, balances, ratios, and temporal variables
- Chronological train, validation, and test split
- Logistic Regression, Random Forest, XGBoost, and LightGBM
- Threshold selection using validation data
- Feature importance and SHAP analysis

## Final Test Results

| Metric | Result |
|---|---:|
| Test transactions | 89,466 |
| Fraud cases | 1,252 |
| True positives | 1,242 |
| False positives | 0 |
| False negatives | 10 |
| Precision | 100.00% |
| Recall | 99.20% |
| F1-score | 99.60% |
| Average Precision | 1.0000 |
| ROC-AUC | 1.0000 |

Selected threshold: 0.8039.

## Visualizations

![Fraud by Transaction Type](images/fraud_by_transaction_type.png)

![Model Comparison](images/model_comparison.png)

![Confusion Matrix](images/confusion_matrix.png)

![Precision Recall Curve](images/precision_recall_curve.png)

![Feature Importance](images/feature_importance.png)

![SHAP Summary](images/shap_summary.png)

## Repository Structure
- `notebooks/` - Project notebook
- `images/` - Generated visualizations
- `results/` - Evaluation metrics and analysis CSV files
- `requirements.txt` - Python dependencies

## Limitations
PaySim is a synthetic benchmark. These results do not establish expected performance on real-world financial transactions. Fraud patterns may be easier to distinguish in simulated data.

## Technologies
Python, Pandas, NumPy, Scikit-learn, Random Forest, XGBoost, LightGBM, SHAP, Matplotlib, Seaborn, Google Colab.

## Reproducibility
Download the PaySim dataset from Kaggle, install the dependencies in requirements.txt, and run the notebook cells in order.

## Dataset Attribution
PaySim dataset by the original authors, distributed through Kaggle under CC BY-SA 4.0. Refer to the dataset page for license and attribution details.
