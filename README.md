# Purchase Intent Prediction using Logistic Regression

This repository presents a practical implementation of **Logistic Regression** on a real-world **e-commerce behavior dataset** to predict whether a user session results in a purchase.

The focus of this project is on:
- applying logistic regression correctly,
- handling real-world data,
- and interpreting model outputs beyond accuracy scores.

---

## Objective

To build a binary classification model that predicts **purchase completion** based on user session activity and traffic information.

**Target Variable**
- `Revenue`  
  - 1 → Purchase occurred  
  - 0 → No purchase  

---

##  Dataset Overview

**Dataset:** Online Shoppers Intention  
**Source:** UCI Machine Learning Repository  

The dataset contains session-level information such as:
- page visit counts and durations
- bounce and exit rates
- traffic source and browser information
- visitor type and time-related attributes

This makes it suitable for modeling **real customer behavior**.

---
Methodology

### Data Preparation
- Converted boolean and object columns to numeric format
- One-hot encoded categorical variables
- Scaled numerical features using standardization

### Model Training
- Logistic Regression trained on a stratified train-test split
- Probability-based predictions used for evaluation

### Evaluation Metrics
- Accuracy
- Precision, Recall, F1-score
- Confusion Matrix
- ROC Curve and AUC score

---
**Model Interpretation**

Logistic Regression coefficients were analyzed to understand:
- which user behaviors increase purchase likelihood
- which features negatively impact conversion probability

This interpretability makes logistic regression a valuable baseline model in business applications.

---
**Tools & Libraries**

- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn

---

**Extensions**

Potential enhancements include:
- threshold optimization for imbalanced data
- regularization (L1/L2)
- feature selection
- comparison with non-linear models

---
**Conclusion**

This project demonstrates how logistic regression can be effectively applied to a real-world e-commerce dataset while maintaining interpretability and strong evaluation practices.

---

**Author**

**Padmapriya**  
AIML Student | Machine Learning  
