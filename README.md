# Fraud Detection System for Digital Payments

## About the Project

This project focuses on detecting fraudulent transactions in a digital payment system using Machine Learning.

Fraudulent transactions are rare compared to genuine transactions, making fraud detection a challenging classification problem. The goal is to identify suspicious payments while reducing unnecessary reviews of genuine transactions.

The project uses a simulated transaction dataset containing payment details, account activity, device information, transaction amounts, and risk indicators.

## Objectives

- Clean and prepare transaction data for analysis.
- Explore fraud patterns and identify important risk indicators.
- Handle imbalanced data using class weighting and oversampling.
- Train and compare multiple Machine Learning models.
- Evaluate models using Precision, Recall, PR-AUC, and ROC-AUC.
- Optimize the prediction threshold based on fraud-related costs.
- Generate transaction risk scores and recommend actions.

## Machine Learning Models

- Logistic Regression
- Random Forest
- Gradient Boosting
- Isolation Forest

## Project Workflow

1. Data Exploration and Cleaning
2. Feature Engineering and Preprocessing
3. Handling Class Imbalance
4. Model Training and Evaluation
5. Cross-Validation and Hyperparameter Tuning
6. Cost-Based Threshold Optimization
7. Fraud Risk Scoring and Transaction Decisions

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab / Jupyter Notebook

## Dataset

The project uses a simulated dataset of 20,060 digital payment transactions.

It includes transaction amounts, merchant categories, payment methods, device information, account activity, and fraud labels.

**Note:** This is a practice dataset and does not contain real payment or customer records.

## Key Learning Outcomes

- Understanding imbalanced classification problems
- Preventing data leakage during model training
- Building Machine Learning pipelines
- Comparing supervised and unsupervised models
- Optimizing classification thresholds using business costs
- Translating model predictions into practical risk decisions

## Project Deliverable

A complete Jupyter Notebook containing data analysis, model development, evaluation, visualizations, and a transaction risk-scoring system.

## Disclaimer

This project is developed for educational and practice purposes. It is not a production-ready fraud detection system.

---

**Author:** Saneet R Nikharge
