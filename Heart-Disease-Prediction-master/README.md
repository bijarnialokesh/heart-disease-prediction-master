# ❤️ Heart Disease Prediction using Logistic Regression

## 📌 Project Overview
Cardiovascular diseases are the leading cause of death worldwide, accounting for approximately **12 million deaths every year** according to the World Health Organization (WHO). Early prediction of heart disease can help in making timely lifestyle and medical interventions, thereby reducing complications.

This project aims to predict the **10-year risk of Coronary Heart Disease (CHD)** using a **Logistic Regression** model trained on the **Framingham Heart Study dataset**.

---

## 🎯 Problem Statement
To build a machine learning classification model that predicts whether a patient has a **10-year risk of developing Coronary Heart Disease (CHD)** based on demographic, behavioral, and medical attributes.

---

## 💡 Solution
A **Logistic Regression** model is implemented to perform binary classification:
- `0` → No risk of CHD within 10 years  
- `1` → Risk of CHD within 10 years  

The model is trained after performing data preprocessing, exploratory data analysis (EDA), and visualization.

---

## 📊 What is Logistic Regression?
Logistic Regression is a statistical and machine learning technique used for **classification problems**. It predicts the probability of a binary outcome using one or more independent variables and applies a **sigmoid function** to map predictions between 0 and 1.

---

## 🗂 Dataset Information
- **Source:** Framingham Heart Study (Kaggle)
- **Total Records:** 4,000+
- **Total Features:** 15
- **Target Variable:** `TenYearCHD`

📎 Dataset file:  
https://github.com/Ravjot03/Heart-Disease-Prediction/blob/master/framingham.csv

---

## 🧬 Features Description

### Demographic Risk Factors
1. `sex` – Male or Female  
2. `age` – Age of the patient  
3. `education` – Education level (1: some high school, 2: high school diploma/GED, 3: some college, 4: college degree)

### Behavioral Risk Factors
4. `currentSmoker` – Whether the patient is a current smoker  
5. `cigsPerDay` – Number of cigarettes smoked per day  

### Medical History Risk Factors
6. `BPMeds` – On blood pressure medication  
7. `prevalentStroke` – History of stroke  
8. `prevalentHyp` – Hypertension  
9. `diabetes` – Diabetes status  

### Clinical Measurements
10. `totChol` – Total cholesterol  
11. `sysBP` – Systolic blood pressure  
12. `diaBP` – Diastolic blood pressure  
13. `BMI` – Body Mass Index  
14. `heartRate` – Heart rate  
15. `glucose` – Glucose level  

### Target Variable
16. `TenYearCHD` – 10-year risk of Coronary Heart Disease

---

## 🛠 Libraries Used
- **Pandas** – Data manipulation  
- **Matplotlib** – Data visualization  
- **Seaborn** – Statistical visualization  
- **Scikit-learn** – Model building and evaluation  

---

## 🔍 Project Workflow
1. Importing required libraries  
2. Loading and reading the dataset  
3. Exploratory Data Analysis (EDA)  
4. Data preprocessing  
   - Handling missing values  
   - Feature selection  
5. Data visualization  
   - Correlation matrix  
   - Pair plots  
   - Count plots  
6. Model building  
   - Feature and target separation  
   - Train-test split  
   - Logistic Regression training  
7. Model evaluation  
   - Accuracy score  
   - Classification report  
   - Confusion matrix  
   - Confusion matrix visualization  

---

## 📈 Model Evaluation Metrics
- Accuracy  
- Precision  
- Recall  
- F1-Score  
- Confusion Matrix  

---

## 🚀 Conclusion
The Logistic Regression model effectively predicts the 10-year risk of coronary heart disease and helps identify important risk factors, enabling early diagnosis and preventive care.

---

## 🔮 Future Improvements
- Use advanced models like Random Forest or XGBoost  
- Hyperparameter tuning  
- Feature importance analysis  
- Model deployment using Flask or Streamlit  

---
