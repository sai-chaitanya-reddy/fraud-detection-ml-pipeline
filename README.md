# Fraud Detection ML Pipeline

## 📌 Project Overview
This project implements an end-to-end Machine Learning pipeline to detect fraudulent
credit card transactions using historical transaction data. The system is designed
to handle highly imbalanced data and focuses on minimizing false negatives, which is
critical in real-world fraud detection scenarios.



## 🎯 Business Problem
Financial fraud leads to significant revenue loss and operational risk. The objective
of this project is to build a predictive system that accurately identifies fraudulent
transactions so that organizations can take proactive action.



## 📊 Dataset Information
- Dataset: Credit Card Fraud Detection Dataset
- Source: Kaggle
- Transactions: 280,000+
- Fraud Cases: < 1% (Highly Imbalanced)

⚠️ Due to GitHub file size limitations, the dataset is not stored in this repository.

🔗 Dataset Link:
https://www.kaggle.com/datasets/saichaitanyareddyai/credit-card-fraud-detection-dataset


## 🧠 Machine Learning Approach
The project follows a structured ML workflow:

1. Data Loading and Inspection
2. Exploratory Data Analysis (EDA)
3. Handling Imbalanced Data
4. Feature Scaling
5. Model Training
6. Model Evaluation
7. Performance Comparison


## 🤖 Models Implemented
- Logistic Regression (Baseline Model)
- Random Forest Classifier


## 📈 Evaluation Metrics
Due to severe class imbalance, traditional accuracy is not sufficient.

Key metrics used:
- Precision
- Recall (Primary Focus)
- F1-Score
- Confusion Matrix

📌 **Recall is prioritized**
to minimize false negatives, as missing a fraudulent transaction is more costly than raising a false alert.



## 🛠️ Technology Stack
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook
