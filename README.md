# 🤖 Diabetes Prediction with PySpark MLlib

## 🌐 Overview

This project builds a **machine learning pipeline using PySpark MLlib** to predict the probability of diabetes based on clinical data.

The goal is to support medical decision-making by identifying patients at risk, using large-scale data processing and distributed machine learning.

---

## 🛠️ Tech Stack

- PySpark (MLlib)
- Spark SQL
- Python
- Machine Learning

---

## 📥 Data Source

- Clinical dataset containing patient health records
- Includes demographic, physiological, and laboratory variables
- Target variable: `diabetes_mellitus`

---

## 🔄 Data Pipeline

### 1. Data Cleaning
- Removed columns with more than 50% missing values  
- Dropped ID columns (no predictive value)  

### 2. Missing Values Treatment
- Numerical columns → median  
- Integer columns → mode  
- Categorical columns → "Uninformed"  

### 3. Encoding
- Categorical variables encoded using index mapping  

### 4. Normalization
- Numerical features scaled by maximum value  

### 5. Class Balancing
- Upsampling using sample weights to handle class imbalance  

---

## 🔀 Train/Test Split

- 75% training  
- 25% validation  
- External test dataset used for final predictions  

---

## 🤖 Models

Two models were trained and compared:

### Logistic Regression
- Interpretable model  
- Useful for understanding feature impact  

### Random Forest
- Captures nonlinear relationships  
- Higher predictive power  

---

## 📊 Evaluation Metrics

- AUC (Area Under ROC Curve)
- Accuracy
- Precision
- Recall
- F1 Score

---

## 📈 Key Results

- Both models achieved good performance (AUC ≈ 0.82)  
- Recall for positive class (~0.7) is relatively high  
- Precision is lower (~0.45–0.48), indicating false positives  
- Random Forest shows better recall and nonlinear modeling capability  

---

## 🧠 Key Insights

- Models tend to prioritize recall over precision (acceptable in medical context)  
- Trade-off between interpretability (Logistic Regression) and performance (Random Forest)  
- Class imbalance significantly impacts results  

---

## 🔧 Improvements Suggested

- Feature selection using importance scores  
- Hyperparameter tuning (Cross Validation)  
- Advanced balancing techniques (e.g., SMOTE outside MLlib)  
- Feature engineering  
- Dimensionality reduction (PCA)  

---

## 🧠 Key Learnings

- Building scalable ML pipelines with PySpark  
- Handling high-dimensional datasets  
- Importance of preprocessing in model performance  
- Evaluating classification models in real-world scenarios  

---

## 🔮 Conclusion

This project demonstrates a complete machine learning workflow using PySpark, from data preprocessing to model evaluation, highlighting the challenges of class imbalance and the importance of choosing the right model for the problem.