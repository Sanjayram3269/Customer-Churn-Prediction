Customer Churn Prediction
Project Overview

Customer churn is a critical business problem where companies aim to identify customers who are likely to discontinue using their services. This project focuses on predicting customer churn using machine learning techniques on a telecom dataset.

Dataset

The Telco Customer Churn dataset was used, which contains customer demographics, service usage details, and billing information. The target variable is Churn, indicating whether a customer has left the service.

Methodology

Data cleaning and preprocessing

Exploratory Data Analysis (EDA) to identify churn patterns

Feature encoding and scaling

Model training using Logistic Regression and Random Forest

Model evaluation using Accuracy, Recall, and ROC-AUC

Models Used

Logistic Regression (baseline model)

Random Forest Classifier (final model)

Results

Random Forest outperformed Logistic Regression by capturing non-linear relationships in the data. Feature importance analysis showed that tenure, monthly charges, and contract type were major factors influencing churn.

Conclusion

The developed model can help businesses identify high-risk customers early and take proactive steps to improve retention and reduce revenue loss.

Technologies Used

Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn