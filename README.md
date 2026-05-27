Project Overview

This project focuses on predicting employee turnover using Machine Learning.
The goal is to identify whether an employee is likely to leave the company based on factors like salary, work-life balance, bonuses, training hours, age, and job satisfaction.

The project uses:

Baseline Logistic Regression
L1 Regularization (Lasso)
L2 Regularization (Ridge)

and compares their performances using evaluation metrics.

📂 Dataset Information

The dataset contains employee-related information such as:

Job Satisfaction
Performance Rating
Years at Company
Work Life Balance
Distance From Home
Monthly Income
Education Level
Age
Number of Companies Worked
Employee Role
Annual Bonus
Training Hours
Department
🎯 Target Variable
Employee_Turnover
0 → Employee Stays
1 → Employee Leaves

⚙️ Technologies Used
Python
Pandas
Scikit-learn
Jupyter Notebook

🚀 Machine Learning Workflow
1. Data Preprocessing
Checked missing values
Feature selection
Data splitting
2. Train-Test Split

Dataset divided into:
80% Training Data
20% Testing Data
🤖 Models Used
Baseline Logistic Regression

A simple Logistic Regression model used as the baseline model.

L1 Regularization (Lasso)

Used to reduce overfitting and perform feature selection by shrinking some coefficients to zero.

L2 Regularization (Ridge)

Used to reduce coefficient magnitudes and improve model generalization.

📊 Evaluation Metrics

The models were evaluated using:

Accuracy Score
Precision Score
Recall Score
F1 Score
📈 Project Outcome

The project successfully predicted employee turnover using Logistic Regression models.

Regularization techniques improved model stability and reduced overfitting.

After comparing all models, the best-performing model was selected based on evaluation metrics.

📌 Key Learning Outcomes
Logistic Regression
Binary Classification
Regularization Techniques
Model Evaluation
Train-Test Splitting
Feature Engineering
▶️ How to Run the Project
Install Required Libraries
pip install pandas  scikit-learn
Run Jupyter Notebook
jupyter notebook

Open the notebook and run all cells.

📷 Example Prediction

The model predicts:

0 → Employee will stay
1 → Employee may leave
📌 Conclusion

This project demonstrates how Machine Learning can help HR departments predict employee resignations and improve employee retention strategies using Logistic Regression and Regularization techniques.
