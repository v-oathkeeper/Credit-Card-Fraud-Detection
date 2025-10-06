# Credit Card Fraud Detection using Machine Learning

## 1. Project Overview
This project aims to build a machine learning model to detect fraudulent credit card transactions. Given a dataset of transactions, the goal is to classify each transaction as either fraudulent or legitimate. This is a classic binary classification problem tackled using various models and data-handling techniques.

---

## 2. Dataset
The dataset used is the "Credit Card Fraud Detection" dataset from Kaggle. It contains anonymized transaction data from European cardholders over a two-day period in September 2013.
- **Source:** [Kaggle Dataset Link](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
- **Key Challenge:** The dataset is highly imbalanced, with fraudulent transactions making up only 0.17% of all transactions.

---

## 3. Methodology
The project followed a standard machine learning workflow:
1.  **Exploratory Data Analysis (EDA):** Analyzed the data to understand its structure and the severe class imbalance.
2.  **Data Preprocessing:** Scaled the `Time` and `Amount` features.
3.  **Handling Imbalance:** Used the SMOTE (Synthetic Minority Over-sampling Technique) on the training data to create a balanced dataset for model training.
4.  **Model Training:** Trained and compared three different models:
    - Logistic Regression (Baseline)
    - Random Forest
    - XGBoost
5.  **Model Evaluation:** Evaluated the models on the unseen test set using a confusion matrix, Precision, Recall, and F1-Score.

---

## 4. Results 🏆
The models were evaluated based on their ability to correctly identify fraudulent transactions (Recall) without flagging too many legitimate ones (Precision).

| Model               | Recall | Precision | F1-Score |
|---------------------|--------|-----------|----------|
| Logistic Regression | 0.92   | 0.06      | 0.11     |
| **Random Forest** | **0.84** | **0.85** | **0.84** |
| XGBoost             | 0.89   | 0.73      | 0.80     |

**Conclusion:** The **Random Forest** model was the champion, providing the best balance between catching fraud and avoiding false alarms, as indicated by its highest F1-Score.

---

## 5. Technologies Used
- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn
- Imbalanced-learn (for SMOTE)
- XGBoost
- Google Colab
