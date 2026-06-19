# Edutech_Data_Science_Task8
## Project Overview
This repository contains a comparative machine learning approach to classify breast tumours as malignant or benign using the classic Breast Cancer dataset from Scikit-Learn.

## Workflow Implemented
- Loaded and analysed the Breast Cancer Dataset.
- Split the dataset for training and unseen testing validation.
- Implemented a baseline Scikit-Learn `DecisionTreeClassifier`.
- Implemented an ensemble `RandomForestClassifier` with 100 estimators.
- Compared metrics and visualised top feature importances.

## Final Findings & Deliverables
- **Decision Tree Accuracy:** ~92.98%
- **Random Forest Accuracy:** ~96.49% (Achieved reduction in variance and improved generalisation).

### 📊 Performance Comparison Report

| Metric / Criteria | Single Decision Tree | Random Forest Ensemble |
| :--- | :--- | :--- |
| **Model Type** | Base Learner (Single Tree) | Ensemble Model (100 Trees) |
| **Test Accuracy** | ~92.98% | **~96.49%** |
| **Overfitting Risk**| High (Prone to noise) | Low (Robust generalization) |
| **Variance** | High Variance | **Low Variance** |

---

##  Interview Questions & Answers

### 1. What is Bagging?
**Answer:** Bagging (Bootstrap Aggregating) is an ensemble method where multiple subsets of the original dataset are created by sampling rows *with replacement* (bootstrap sampling). A base model (like a decision tree) is trained on each subset independently, and their outputs are combined via majority voting (classification) or averaging (regression) to reduce variance.

### 2. How does Random Forest select features?
**Answer:** Unlike standard decision trees that evaluate all available features for a split, Random Forest selects a **random subset of features** (typically $\sqrt{p}$ features) at each node split. It then searches only within that random subset for the best splitting variable, ensuring the individual trees are highly uncorrelated.
