# **German Credit Risk Prediction**

This project predicts credit risk using the German Credit Dataset. The goal is to classify whether a customer is likely to default on a loan (Risk: Yes or No). The workflow includes data exploration, preprocessing, feature engineering, model training, evaluation, PCA for dimensionality reduction, and deployment using Tkinter.

## **📊 Dataset**

* German Credit Dataset (CSV/Excel format)

* Features include Age, Sex, Job, Housing, Saving accounts, Checking account, Credit amount, Duration, Purpose

* Contains demographic and financial information of customers for credit risk assessment

## **🧰 Tech Stack**

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Tkinter

## **🧠 Models Used**

* Logistic Regression

* Random Forest

* SVM

* AdaBoost

Cross-validation is used to select the best model. PCA is applied to reduce dimensions and speed up algorithms.

## **🚀 How to Run**

1. Install dependencies: `pip install -r requirements.txt`

2. Open `german_credit.ipynb` in Jupyter Notebook and run all cells to see analysis, visualizations, and model performance.

## **📌 Highlights**

* End-to-end machine learning workflow

* Feature encoding using dummy variables and label encoding

* Correlation heatmap and data visualizations

* Model evaluation with focus on False Positives and False Negatives

* PCA for dimensionality reduction

* Deployment with Tkinter GUI for interactive predictions

