# PulseGym Membership Churn Prediction

## Project Overview
PulseGym Membership Churn Prediction is a Data Science project focused on predicting which gym memberships are likely to be cancelled, allowing the management team to take proactive retention actions.

The project uses historical membership, member, attendance, payment, and support ticket data to build a reliable classification model and explain the factors associated with membership cancellations.

## Business Problem
PulseGym loses members regularly. The goal is to predict which memberships are likely to be cancelled before they leave, so the gym can reach out to at-risk members in time.

A membership is considered cancelled if the member does not start a new membership within 30 days after its end date.

## Dataset
The dataset covers January 2025 through September 30, 2026.

The project includes seven CSV files:

- `members.csv` – Member demographic and registration information.
- `memberships.csv` – Membership plans, dates, pricing, and payment methods.
- `attendance.csv` – Gym check-ins, visit durations, and activities.
- `payments.csv` – Payment attempts, amounts, and statuses.
- `support_tickets.csv` – Member complaints and support topics.
- `train_labels.csv` – Historical membership cancellation labels.
- `scoring_list.csv` – Memberships requiring predictions.

## Project Objectives
- Perform comprehensive data quality assessment.
- Clean and prepare the datasets.
- Conduct exploratory data analysis (EDA).
- Develop meaningful features while preventing data leakage.
- Build and evaluate machine learning models.
- Apply time-aware validation.
- Interpret model predictions.
- Generate final membership cancellation predictions.

## Evaluation
The primary evaluation metric is F1-score for the cancelled class (1).

Additional evaluation metrics include:
- Precision
- Recall
- Confusion Matrix

## Project Structure
```text
pulsegym-membership-churn-prediction/
├── data/
│   ├── raw/
│   ├── processed/
│   └── features/
├── notebooks/
├── src/
├── models/
├── reports/
│   └── figures/
├── outputs/
├── README.md
├── requirements.txt
└── .gitignore
```

## Methodology
1. Data Understanding
2. Data Cleaning
3. Exploratory Data Analysis
4. Feature Engineering
5. Model Development
6. Time-Aware Validation
7. Model Explainability
8. Final Prediction & Submission

## Deliverables
- `predictions.csv`
- Reproducible notebook/code
- Final report (maximum two pages)

## Tools & Technologies
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, SHAP, Jupyter Notebook.

## Disclaimer
The project aims to identify patterns associated with membership cancellation and support data-driven retention decisions. Model predictions are probabilistic and should not be interpreted as certainty about individual members.