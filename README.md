# ChurnIQ

### Customer Intelligence & Predictive Churn Analytics Platform

ChurnIQ is an end-to-end data science and machine learning platform designed to help businesses understand customer behaviour, predict customer churn, identify high-risk customers, and estimate potential recurring revenue at risk.

The platform combines data analytics, predictive machine learning, explainable AI, customer segmentation, and revenue intelligence in a unified application.

## 1. Business Problem

Customer churn is a major challenge for subscription-based businesses. When customers discontinue their subscriptions, businesses lose recurring revenue and may incur additional customer acquisition costs.

Traditional reporting can describe historical churn, but it does not necessarily identify which customers are likely to leave or explain the factors influencing their decisions.

ChurnIQ aims to address this challenge through predictive analytics and actionable customer intelligence.

## 2. Project Objectives

- Analyse customer demographics, services, contracts, and billing behaviour.
- Identify patterns associated with customer churn.
- Predict individual customer churn probabilities.
- Explain predictions using interpretable machine learning techniques.
- Segment customers according to churn risk and business value.
- Estimate monthly recurring revenue exposed to churn risk.
- Support data-driven customer retention decisions.

## 3. Core Modules

| Module                | Purpose                                                   |
| --------------------- | --------------------------------------------------------- |
| Customer Analytics    | Explore customer behaviour and historical churn patterns. |
| Churn Prediction      | Estimate individual customer churn probabilities.         |
| Explainable AI        | Identify important factors behind model predictions.      |
| Customer Segmentation | Group customers by risk, value, and behaviour.            |
| Revenue Intelligence  | Estimate monthly revenue exposed to churn risk.           |
| Customer Management   | Search customer profiles and review prediction results.   |

## 4. Technology Stack

**Programming:** Python

**Data Analysis:** Pandas, NumPy

**Visualisation:** Matplotlib, Seaborn, Recharts

**Machine Learning:** Scikit-learn, XGBoost

**Explainable AI:** SHAP

**Backend:** FastAPI, Uvicorn

**Frontend:** Next.js, Tailwind CSS

**Database:** SQLite initially, with PostgreSQL as a potential upgrade

**Development Tools:** Git, GitHub, VS Code, Jupyter Notebook

## 5. Dataset

The initial development phase will use the IBM Telco Customer Churn dataset.

The dataset contains customer information, subscribed services, contract details, billing information, and churn labels.

It will be used for exploratory data analysis, feature engineering, model training, and evaluation.

## 6. Machine Learning Approach

The initial modelling phase will evaluate:

- Logistic Regression
- Random Forest
- XGBoost

Models will be compared using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- PR-AUC
- Confusion Matrix

Model selection will consider business objectives, particularly the ability to identify customers at risk of churn.

SHAP will be used to investigate global feature importance and individual customer predictions.

## 7. Revenue Intelligence

ChurnIQ will estimate expected monthly recurring revenue exposure using customer-level churn probabilities and monthly charges.

Expected monthly revenue exposure:

`Sum of (Churn Probability × Monthly Charges)`

This is an analytical estimate of revenue exposure, not a guaranteed financial loss.

## 8. System Architecture

The planned workflow is:

1. Data ingestion
2. Data validation and cleaning
3. Exploratory data analysis
4. Feature engineering
5. Model training and evaluation
6. Explainability and customer segmentation
7. Model and data persistence
8. FastAPI backend development
9. Database integration
10. Interactive dashboard development

## 9. Project Status

**Current phase:** Project setup and documentation.

The project is being developed incrementally, with version control and a feature-branch workflow.

## 10. Future Enhancements

- Batch churn prediction
- Prediction history
- Model monitoring
- API testing and documentation
- Docker containerisation
- Automated testing and CI/CD
- PostgreSQL integration
- Model performance monitoring

## 11. Disclaimer

ChurnIQ is an educational and portfolio project. Predictions and revenue exposure estimates are based on historical data and model assumptions. They should support, not replace, business judgement.
