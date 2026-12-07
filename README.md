# Bias Audit of a Hiring Algorithm

## Project Overview
This project focuses on identifying, analyzing, and mitigating demographic bias in a Machine Learning classification model using IBM AI Fairness 360 (AIF360).

The Adult Census Income dataset is used as a proxy dataset to demonstrate fairness auditing techniques.

## Objectives
- Identify demographic bias in machine learning predictions.
- Evaluate fairness using Demographic Parity and Equalized Odds.
- Apply bias mitigation techniques.
- Explain model predictions using SHAP.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- IBM AI Fairness 360
- SHAP
- Matplotlib
- Jupyter Notebook

## Methodology
1. Data preprocessing and preparation.
2. Training a Logistic Regression model.
3. Measuring demographic fairness.
4. Applying Reweighing for bias mitigation.
5. Applying Equalized Odds Post-processing.
6. Using SHAP for model explainability.

## Results

| Model | Accuracy | Demographic Parity Difference | Equalized Odds Difference |
|---|---:|---:|---:|
| Original Model | 0.855 | 0.183 | 0.108 |
| Reweighing | 0.845 | 0.083 | 0.156 |
| Post-processing | 0.828 | 0.092 | 0.036 |

## Key Findings
- Reweighing improved Demographic Parity.
- Post-processing improved Equalized Odds.
- Fairness improvements involved some reduction in accuracy.
- SHAP helped explain individual model predictions.

## Tools & Libraries
Python, Scikit-learn, AIF360, SHAP, Pandas, NumPy and Matplotlib.

## Author
Tejas Mishra

## Note
The Adult Census Income dataset is used as a proxy for demonstrating fairness auditing methods. It is not actual hiring data.
