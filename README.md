# Diabetes Classification Using Machine Learning

## Project Overview
This project aims to design, train, and evaluate supervised machine learning models
to classify individuals as **Diabetic (Positive)** or **Non-Diabetic (Negative)**
based on clinical symptoms and demographic characteristics.

The analysis is implemented in **R** and follows a complete data science workflow,
including preprocessing, exploratory data analysis, and model comparison.

---

## Objectives
- Predict the target variable `DiabeticClass`
- Apply supervised machine learning algorithms
- Identify important clinical symptoms related to diabetes
- Compare model performance using standard evaluation metrics

---

## Dataset Description
- **Number of observations:** 520
- **Number of features:** 18
- **Target variable:** `DiabeticClass` (Positive / Negative)

### Key Features
- Age  
- Gender  
- Excess Urination  
- Polydipsia  
- Sudden Weight Loss  
- Fatigue  
- Polyphagia  
- Blurred Vision  
- Obesity  
- Other diabetes-related symptoms  

---

## Data Preprocessing
- Validation of age range
- Handling missing values
- **KNN Imputation** for numerical variables
- Removal of imputation indicator variables
- Outlier inspection
- Data preparation for modeling

---

## Exploratory Data Analysis (EDA)
- Age distribution using histograms and density plots
- Frequency analysis of clinical symptoms
- Boxplots and violin plots comparing age across diabetic classes

---

## Machine Learning Models
The following supervised learning models are implemented:
- Random Forest
- Artificial Neural Network (ANN)
- Decision Tree
- K-Nearest Neighbors (KNN)

---

## Model Evaluation
Models are evaluated using:
- Accuracy
- Recall
- Confusion Matrix
- ROC Curve and AUC

---

## Tools & Libraries
- R
- tidyverse
- caret
- randomForest
- nnet
- rpart
- kknn
- pROC
- VIM
- ggplot2

---

## Repository Contents
- `پروژه2_فرشته تابعی.html` – Full project report including code, analysis, and visualizations
- `Diabetes (1).csv` – Raw dataset

---

## Notes
This project was developed as an **individual academic assignment**
for educational and research purposes.
