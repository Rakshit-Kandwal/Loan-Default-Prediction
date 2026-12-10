Loan Default Prediction

Project Overview
This project predicts whether a bank loan application will be approved or not, based on customer details like Income, Credit History, Education, Loan Amount, and Property Area. It helps banks to identify risky customers before giving a loan and reduce NPA (Non-Performing Assets).

Dataset has 614 loan applications.

Tech Stack
- Python, Pandas, NumPy, Matplotlib, Seaborn
- Scikit-learn - Logistic Regression, Random Forest
- Jupyter Notebook

Dataset
- Source: Kaggle - Loan Prediction Problem Dataset
- Rows: 614
- Target Variable: Loan_Status (1 = Approved, 0 = Not Approved)
- Important Features: Credit_History, ApplicantIncome, LoanAmount, Education, Property_Area

Key Steps

1. Data Cleaning
Filled missing values. Numeric columns like LoanAmount were filled with Median, and Categorical columns like Gender, Married were filled with Mode.

2. Encoding
Converted categorical columns like Gender, Married, Education, Property_Area into numbers using LabelEncoder, because machine learning models understand only numbers.

3. Train-Test Split
Split data into 80% Train and 20% Test. Model was trained on 80% and tested on 20% unseen data.

4. Model Building
Built and compared two models:
1. Logistic Regression
2. Random Forest Classifier (100 Trees)

5. Evaluation
Evaluated using Accuracy, Confusion Matrix, Precision, Recall, and F1-Score. Did not rely only on Accuracy.

Results

Logistic Regression
- *Accuracy:* 83%
- Best model for this dataset

Random Forest
- *Accuracy:* 75.6%
- *Confusion Matrix:* [[10, 25], [5, 75]]
- *Explanation:*
    - 75 - Correctly predicted Approved
    - 10 - Correctly predicted Not Approved
    - 25 - Wrongly predicted Approved (Risky for Bank)
    - 5 - Wrongly predicted Not Approved

Conclusion

Logistic Regression performed better than Random Forest because the dataset is very small (614 rows). On small datasets, a simple model generalizes better, while Random Forest overfits.

Credit_History was found to be the most important feature for loan approval. This model can help banks to take faster and safer loan decisions

DataSet

https://www.kaggle.com/datasets/altruistdelhite04/loan-prediction-problem-dataset
