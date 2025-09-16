Enhancing predictive Accuracy of Machine Learning Models in Fraud Detection for E-commerce Transactions. 

Introduction

This project explores fraud detection in e-commerce and financial transactions using advanced machine learning methods. The goal is to build a robust and explainable system that not only identifies fraudulent activities but also withstands adversarial attacks designed to bypass detection.

The project combines hybrid sampling strategies to tackle class imbalance, integrates adversarial robustness techniques, and leverages explainable AI (XAI) methods to ensure transparency and fairness in decision-making.

Key Features

Data Collection: Real-world datasets such as IEEE-CIS Fraud Dataset (mobile/e-commerce).

Data Preprocessing: Class imbalance handling with A-SMOTE and dynamic undersampling, feature engineering, and normalization.

Model Development:

Logistic Regression (baseline)

XGBoost (with SHAP support for interpretability)

LightGBM (scalability and real-time suitability)

Adversarial Robustness: Tested against FGSM and PGD attacks with lightweight adversarial training.

Hybrid Sampling Strategy: Combination of SMOTE oversampling and dynamic undersampling.

Evaluation Metrics: AUC-ROC, F1-score, G-Mean, False Negative Rate, Latency.

Explainability: SHAP and LIME visualizations to interpret decisions and debug model errors.

Ethical Compliance: GDPR-compliant anonymization, bias mitigation, and fairness audits.

Objectives

To build an accurate fraud detection system that handles highly imbalanced data.

To improve model resilience against adversarial evasion techniques.

To Enhance interpretability for regulatory and business use cases.

To ensure fairness, transparency, and ethical compliance in predictions.

Tech Stack

Languages: Python (Pandas, NumPy, Scikit-learn)

Libraries/Frameworks: XGBoost, LightGBM, SHAP, LIME

Tools: Jupyter Notebook, Git, PowerPoint (for visualization and presentation)

Environment: Virtualenv / venv

Project Structure
project/
│
├── data/                # Datasets (raw and processed)
├── notebooks/           # Jupyter notebooks for analysis
├── src/                 # Source code (data prep, models, training, evaluation)
├── results/             # Model outputs, metrics, plots
├── requirements.txt     # Dependencies
└── README.md            # Project introduction

Results (Planned/Expected)

Improved fraud detection rates while reducing false negatives.

Resilient performance under adversarial attack simulations.

Transparent explanations of predictions via SHAP and LIME plots.

Future Work

Deployment of the model in a real-time fraud detection pipeline.

Continuous adaptation against evolving adversarial attack strategies.

Integration with business dashboards for real-time monitoring.

Author

Oluwasomidotun Afolayan
MSc Big Data Analytics – Sheffield Hallam University
