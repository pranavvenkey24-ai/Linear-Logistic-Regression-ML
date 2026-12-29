# Linear and Logistic Regression using Scikit-learn

## Project Overview

This project explores and implements Linear Regression and Logistic Regression using Scikit-learn. It covers exploratory data analysis, data preprocessing, model training, evaluation, hyperparameter tuning, and coefficient interpretation.

## Datasets

### 1. California Housing Dataset
- **Task:** Regression
- **Samples:** 20,640
- **Features:** 8
- **Target:** Median house value (`MedHouseVal`)

### 2. Breast Cancer Wisconsin Dataset
- **Task:** Binary Classification
- **Samples:** 569
- **Features:** 30
- **Target:** Diagnosis (Malignant / Benign)

Both datasets are obtained using Scikit-learn's built-in dataset loaders.

## Methodology

1. Dataset loading and exploratory data analysis
2. Missing value and duplicate checks
3. Correlation analysis and visualization
4. Train-test splitting
5. Linear Regression model implementation
6. Logistic Regression with feature scaling
7. Model evaluation using appropriate metrics
8. Hyperparameter tuning using GridSearchCV
9. Model coefficient interpretation
10. Comparison of baseline and tuned models

## Results

### Linear Regression

| Metric | Test Result |
|---|---:|
| RMSE | 0.7456 |
| MAE | 0.5332 |
| R² Score | 0.5758 |

### Logistic Regression

| Metric | Baseline Model | Tuned Model |
|---|---:|---:|
| Accuracy | 98.25% | 97.37% |
| Precision | 98.61% | 97.26% |
| Recall | 98.61% | 98.61% |
| F1 Score | 98.61% | 97.93% |

**Note:** Classification precision, recall and F1-score use benign (target = 1) as the positive class.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Jupyter Notebook

## Key Learnings

- Understanding regression and classification workflows
- Applying feature scaling through Scikit-learn pipelines
- Evaluating models using appropriate performance metrics
- Performing hyperparameter optimization with GridSearchCV
- Interpreting model coefficients and comparing model performance
