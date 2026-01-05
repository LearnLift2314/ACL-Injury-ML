# AI-Assisted ACL Injury Risk & Recovery Time Prediction

## Overview
This repository contains a Python-based machine learning project that analyzes ACL-related datasets to address two tasks: ACL injury risk classification and ACL recovery time prediction. The project is implemented entirely in Python and is designed to run in a Jupyter Notebook or Google Colab environment.

---

## Project Structure
.
├── AI_ML_ACL_Project.ipynb
├── AI & Machine Learning 1 - Injury Risk.xlsx
├── AI & Machine Learning 2 - Recovery Time.xlsx
├── README.md
---

## Methods

### ACL Injury Risk Classification
This section performs binary supervised classification to predict ACL injury risk. The code manually oversamples injury cases to address class imbalance, applies class-weighted models, and performs automatic probability threshold tuning using F1-score optimization. Model performance is evaluated using accuracy, precision, recall, ROC-AUC, and confusion matrices. SHAP values are used to explain feature importance for the Random Forest classifier.

### ACL Recovery Time Prediction
This section performs supervised regression to predict post-injury rehabilitation time in weeks. Categorical variables are encoded using LabelEncoder, features are scaled using StandardScaler, and model performance is evaluated using RMSE, MAE, and R² score. Predicted versus actual recovery times are visualized to assess regression performance.

---

## Models Used

### Classification Models
- Logistic Regression (class-weighted)
- Random Forest Classifier (class-weighted with optimized decision threshold)

### Regression Models
- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor

---

## Technologies & Libraries Used
- Python
- Pandas
- NumPy
- Scikit-learn
- SHAP
- Matplotlib
- Seaborn

---

## Output Files
The project generates the following figures:
- Fig_15.pdf – Optimized confusion matrix for ACL injury risk classification
- Fig_16.pdf – SHAP feature importance heatmap
- Fig_17.pdf – Predicted vs. actual recovery time plot

---

## How to Run Locally

### Install Dependencies
```bash
pip install pandas numpy scikit-learn shap matplotlib seaborn

### Required Data Files

Ensure the following Excel files are located in the same directory as the notebook:

AI & Machine Learning 1 - Injury Risk.xlsx

AI & Machine Learning 2 - Recovery Time.xlsx

### Run Instructions

Open the notebook in Jupyter Notebook or Google Colab and run all cells from top to bottom.

### Reproducibility

All preprocessing, modeling, and evaluation steps are fully contained within the notebook. Random states are fixed where applicable to ensure reproducibility. No external APIs or pretrained models are used.

### Author
Ben Zhang
