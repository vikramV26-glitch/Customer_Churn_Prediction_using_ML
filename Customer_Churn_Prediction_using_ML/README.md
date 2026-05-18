Customer Churn Prediction using Machine Learning

1.OVER REVIEW

This project predicts customer churn using Machine Learning algorithms. The goal is to identify customers who are likely to leave a company based on customer-related features such as demographics, services, account information, and billing details.
The project includes:
•	Data Cleaning
•	Exploratory Data Analysis (EDA)
•	Data Preprocessing
•	Handling Imbalanced Data using SMOTE
•	Model Training and Evaluation
•	Hyperparameter Tuning
•	Feature Importance Analysis

2.Project Workflow

1.	Importing Required Libraries
2.	Loading and Understanding Dataset
3.	Exploratory Data Analysis (EDA)
4.	Data Preprocessing
5.	Splitting Training and Testing Data
6.	Handling Class Imbalance using SMOTE
7.	Model Training
8.	Model Evaluation
9.	Hyperparameter Tuning
10.	Feature Importance Visualization

3.Technologies Used
    3(a) Programming Language
              •	Python
    3(b) Libraries
              •	NumPy
              •	Pandas
              •	Matplotlib
              •	Seaborn
              •	Scikit-learn
              •	XGBoost
              •	Imbalanced-learn (SMOTE)

4.Machine Learning Models Used

      •	Decision Tree Classifier
      •	Random Forest Classifier
      •	XGBoost Classifier

5.Dataset Information

The dataset contains customer information such as:
•	Gender
•	Senior Citizen Status
•	Partner & Dependents
•	Tenure
•	Phone Service
•	Internet Service
•	Contract Type
•	Payment Method
•	Monthly Charges
•	Total Charges
•	Churn Status

    Target Variable:
      •	Churn

6.Data Preprocessing

The following preprocessing steps were performed:
•	Removed unnecessary columns like Customer ID
•	Handled missing values
•	Converted categorical columns using Label Encoding
•	Split dataset into training and testing sets
•	Balanced the dataset using SMOTE

7.Exploratory Data Analysis (EDA)

EDA was performed to understand:
•	Distribution of numerical features
•	Relationship between features and churn
•	Correlation between numerical columns
•	Outliers using box plots
•	Categorical feature distributions
Visualizations used:
•	Histograms
•	Count Plots
•	Box Plots
•	Heatmaps

8.Model Evaluation Metrics

The models were evaluated using:
•	Accuracy Score
•	Precision Score
•	Recall Score
•	F1 Score
•	Confusion Matrix
•	Cross Validation Score

9.Results
Among the trained models, Random Forest achieved the best performance with higher accuracy and better prediction capability.
Feature Importance
Feature importance analysis was performed to identify the most important factors affecting customer churn.

10.Project Structure
Customer-Churn-Prediction/
¦
+-- Customer_Churn_Prediction_using_ML.ipynb
+-- README.md
+-- requirements.txt
+-- dataset.csv

 11.Future Improvements
•	Deploy the model using Streamlit or Flask
•	Improve model performance with advanced tuning
•	Add more visualization dashboards
•	Use Deep Learning models
•	Deploy on cloud platforms

12.Sample Output
The model predicts whether a customer is likely to:
•	Stay with the company
•	Leave the company (Churn)
________________________________________
Author
Vikram V
________________________________________
 
