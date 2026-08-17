# Breast Cancer Mortality and Survival Prediction

This project explores whether machine learning can support breast cancer outcome analysis using structured patient data. It includes classification models for mortality status prediction and regression models for estimating survival months among patients who did not survive.

> This is an academic machine learning project. It is not a clinical tool and should not be used for medical decision-making.

## Project Overview

The workflow is split across three notebooks:

- `Notebook1.ipynb` - data understanding, cleaning, transformation, encoding, and preparation of classification/regression datasets.
- `Notebook2.ipynb` - mortality-status classification using Logistic Regression, Naive Bayes, and K-Nearest Neighbours.
- `Notebook3.ipynb` - probability-based voting ensemble classification plus survival-month regression using Multiple Linear Regression and Decision Tree Regression.

## Methods Used

- Missing-value analysis and imputation
- Invalid/outlier value handling
- Categorical encoding
- Train-test splitting with stratification for classification
- Feature scaling with `StandardScaler`
- Classification model comparison:
  - Logistic Regression
  - Gaussian Naive Bayes
  - K-Nearest Neighbours
  - Soft Voting Ensemble
- Regression model comparison:
  - Multiple Linear Regression
  - Decision Tree Regressor
- Model evaluation using:
  - Accuracy, precision, recall, F1-score, AUC-ROC
  - MSE, RMSE, R-squared

## Key Findings

- Logistic Regression achieved the strongest overall classification accuracy in the tested classification models.
- Naive Bayes and the soft voting ensemble performed better for detecting more of the minority mortality class, but with lower overall accuracy.
- Decision Tree Regression performed better than Multiple Linear Regression for survival-month prediction in this dataset, although both regression models showed limited predictive strength.
- The project highlights the importance of avoiding target leakage, checking class imbalance, and discussing ethical limitations in healthcare machine learning.

## Repository Contents

```text
.
├── Notebook1.ipynb
├── Notebook2.ipynb
├── Notebook3.ipynb
├── cleaned_breast_cancer_dataset.csv
├── mortality_classification_data.csv
├── survival_months_regression_data.csv
├── requirements.txt
├── README.md
└── .gitignore
```

Institution-provided coursework files, lecture notes, reports, temporary files, and private documents are excluded through `.gitignore`.

## How To Run

1. Create and activate a Python environment.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Run the notebooks in order:

```text
Notebook1.ipynb
Notebook2.ipynb
Notebook3.ipynb
```

Notebook 1 prepares the cleaned and model-specific datasets used by Notebooks 2 and 3.

## Ethical Note

Healthcare prediction models can create harm if used without clinical validation. This project is intended for educational purposes only. The models should be interpreted as exploratory analysis, not as a replacement for professional medical judgement.

## Suggested LinkedIn Summary

Built an academic breast cancer outcome prediction project using Python, pandas, and scikit-learn. The project covers data cleaning, target leakage prevention, classification, regression, ensemble learning, model evaluation, and ethical limitations in healthcare ML.
