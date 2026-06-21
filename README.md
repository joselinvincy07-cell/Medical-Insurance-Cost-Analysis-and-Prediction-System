# Medical Insurance Cost Analysis and Prediction System

## Abstract

The Medical Insurance Cost Analysis and Prediction System is a Machine Learning project developed to analyze factors affecting medical insurance charges and predict insurance costs based on user information. The project uses data preprocessing, visualization techniques, and predictive models to identify relationships between attributes such as age, BMI, smoking status, and medical expenses. The system helps insurance companies and individuals estimate healthcare costs more accurately.

## Introduction

Medical insurance costs vary depending on several factors, including age, lifestyle, and health conditions. Predicting insurance charges manually can be difficult and time-consuming. This project applies Machine Learning algorithms to analyze insurance data and predict medical expenses efficiently. It also provides visual insights into the dataset through charts and graphs.

## Objectives

*Analyze medical insurance data.
*Identify factors influencing insurance charges.
*Visualize data using graphs and charts.
*Predict insurance costs using regression models.
*Classify insurance expenses into high-cost and low-cost categories.

##Technologies Used

*Python
*Pandas
*NumPy
*Matplotlib
*Seaborn
*Scikit-Learn
*Google Colab
*Dataset Description
*Feature
*Description
*Age
*Age of the individual
*Sex
*Gender of the individual
*BMI
*Body Mass Index
*Children
*Number of dependents
*Smoker
*Smoking status
*Region
*Residential region
*Charges
*Medical insurance cost
*Methodology
### 1. Data Preprocessing
Load dataset.
Check missing values.
Remove duplicate records.
Convert categorical data into numerical format using Label Encoding.

### 2. Exploratory Data Analysis
Age Distribution
-<img width="837" height="553" alt="Screenshot 2026-06-21 203149" src="https://github.com/user-attachments/assets/44b03b01-ddb4-4aba-9b45-0494f2119079" />

BMI Distribution
-<img width="687" height="460" alt="Screenshot 2026-06-21 203214" src="https://github.com/user-attachments/assets/84336206-84af-4672-9e85-ed0e7bc72e75" />

Insurance Charges Distribution
-<img width="687" height="452" alt="Screenshot 2026-06-21 203250" src="https://github.com/user-attachments/assets/86a0cbb0-b1c3-404b-a352-6c725ecad899" />

Age vs Charges Analysis
-<img width="713" height="468" alt="Screenshot 2026-06-21 203313" src="https://github.com/user-attachments/assets/e45a66e6-f559-4c87-8472-6ec47417752c" />

BMI vs Charges Analysis
-<img width="748" height="475" alt="Screenshot 2026-06-21 203329" src="https://github.com/user-attachments/assets/1be3e51c-595e-4726-a81b-53264e49372b" />

Smoker vs Charges Comparison
-<img width="747" height="467" alt="Screenshot 2026-06-21 203350" src="https://github.com/user-attachments/assets/e3fbe44a-0e08-4b06-8a16-fc837d717662" />

Region-wise Insurance Charges
-<img width="733" height="471" alt="Screenshot 2026-06-21 203419" src="https://github.com/user-attachments/assets/d468637b-eea8-45df-8fdc-7300abdf90b2" />

Correlation Heatmap
-<img width="637" height="455" alt="Screenshot 2026-06-21 203439" src="https://github.com/user-attachments/assets/ed815cd0-a8ed-43b9-b45a-fb930b9d8e0b" />

### 3. Model Building

Linear Regression
Predicts insurance charges using age as the independent variable.
Multiple Linear Regression
Predicts insurance charges using:
Age
BMI
Children
Smoker Status
Logistic Regression
Classifies insurance costs into:
High Insurance Cost
Low Insurance Cost
Results
The models are evaluated using:
Regression Metrics
R² Score
Classification Metrics
Accuracy Score
Confusion Matrix
The results indicate that smoking status, BMI, and age significantly influence insurance charges.

## Advantages

Fast prediction of insurance costs.
Easy analysis of healthcare expenses.
Helps insurance companies assess risk.
Supports data-driven decision making.
Future Scope
Implement advanced algorithms such as Random Forest and XGBoost.
Improve prediction accuracy.
Develop a web application interface.
Enable real-time insurance cost prediction.

##Conclusion

The Medical Insurance Cost Analysis and Prediction System successfully analyzes medical insurance data and predicts insurance charges using Machine Learning techniques. The project demonstrates the effectiveness of data analytics and predictive modeling in the healthcare insurance sector, helping stakeholders make informed decisions and estimate insurance expenses more accurately.
