# 🫀 A Risk Stratification System for Early Identification of Heart Attack Susceptibility in Patients

---

## 🎯 Objectives
To develop a predictive system for early identification of heart attack risk using clinical data and patient health attributes. The goal is to extract key risk factors and support data-driven clinical decision-making for early detection.

---

## 🏥 Business Problem
- This is a medical domain problem focused on early identification of heart attack risk in patients using clinical data.  
- The goal is to build a risk prediction system that supports healthcare professionals in early detection and timely intervention.

---

## 📊 Data Availability
- The dataset was available in CSV format and directly imported using pandas for analysis and model building.  
- The dataset contains approximately 4240 patient records used for training and evaluation.

---

## 📜 Historical Data
- The dataset represents historical patient records collected from past clinical observations and medical examinations.  
- It includes health parameters such as vitals, lifestyle habits, and medical history.  
- This data was used to build and evaluate the heart attack risk prediction model.

---

## 🧠 Techniques Used
- **Modeling Techniques:** Logistic Regression, KNN, Naive Bayes, SVC  
- **Sampling Technique:** SMOTE for handling class imbalance  
- **Feature Analysis:** Correlation, VIF, RFE  
- **X-variable Analysis:** Statistical correlation checks  

---

## 🔄 Workflow

- Loaded the dataset from CSV using pandas for initial exploration and analysis.  
- Performed data cleaning including handling missing values, removing duplicates, treating outliers, and correcting inconsistencies.  
- Conducted multicollinearity checks using correlation analysis and VIF to understand relationships between variables.  
- Performed Exploratory Data Analysis (EDA) including univariate and bivariate analysis to understand data distribution and patterns.  
- Applied feature selection techniques using correlation analysis and RFE; retained all relevant features for modeling.  
- Split the dataset into training and testing sets for model evaluation.  
- Applied SMOTE on training data to handle class imbalance and improve minority class learning.  
- Built multiple machine learning models including Logistic Regression, KNN, Naive Bayes, and SVC.  
- Performed hyperparameter tuning (especially SVC) to improve model performance and stability.  
- Evaluated models using classification metrics such as precision, recall, F1-score, and ROC-AUC.  
- Compared all models and selected the best-performing model based on overall performance and generalization ability.
---

## 📈 Metrics
- Precision, Recall, F1-score, ROC-AUC  
- Decile analysis and correlation checks  
- Model comparison to select best performer  

---

## ⚙️ Tuning Parameters
- SVC tuned using kernel, C, and gamma parameters  

---

## ⚠️ Challenges
- Severe class imbalance  
- Bias towards class 0 even after SMOTE  
- Difficulty achieving stable recall for class 1  

---

## 🧾 Conclusion
- Complex models showed overfitting, while tuned SVC gave stable results.  
- Final model achieved:
  - Recall (Risk class): 60%  
  - Recall (No-risk class): 68%  
  - Accuracy: 66%  
- Performance is limited due to imbalanced and insufficient data quality.  
- Better balanced data is required for reliable medical prediction.

---

## 👩‍💻 Author
Sneha Manocha
