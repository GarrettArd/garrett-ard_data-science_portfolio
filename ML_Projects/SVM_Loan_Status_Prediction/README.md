# 🏦 Loan Status Prediction — Support Vector Machine

Predicts whether a loan application will be **approved** or **denied** using a Support Vector Machine (SVM) classifier trained on applicant demographic and financial data.

---

## Project Structure

```
loan-status-prediction/
├── loan_svm.ipynb                        # Main notebook
├── train_u6lujuX_CVtuZ9i__1_.csv        # Training dataset
└── README.md
```

---

## Dataset

| Property | Value |
|---|---|
| Source | [Loan Prediction Dataset — Kaggle](https://www.kaggle.com/datasets/altruistdelhite04/loan-prediction-problem-dataset) |
| Rows | 614 |
| Features | 11 |
| Target | `Loan_Status` (Y = Approved, N = Denied) |

**Features used:**

| Feature | Type | Description |
|---|---|---|
| `Gender` | Categorical | Male / Female |
| `Married` | Categorical | Applicant marital status |
| `Dependents` | Numerical | Number of dependents |
| `Education` | Categorical | Graduate / Not Graduate |
| `Self_Employed` | Categorical | Self-employed status |
| `ApplicantIncome` | Numerical | Monthly income of applicant |
| `CoapplicantIncome` | Numerical | Monthly income of co-applicant |
| `LoanAmount` | Numerical | Loan amount requested (thousands) |
| `Loan_Amount_Term` | Numerical | Loan term in months |
| `Credit_History` | Binary | Meets credit guidelines (1/0) |
| `Property_Area` | Categorical | Urban / Semiurban / Rural |

---

## Workflow

1. **Data Loading** — Load CSV with pandas
2. **EDA** — Visualize class distribution, categorical breakdowns, and a correlation heatmap
3. **Preprocessing**
   - Drop `Loan_ID` (identifier column)
   - Impute missing values — mode for categoricals, median for `LoanAmount`
   - Label encode all categorical features
4. **Train/Test Split** — 80/20 split, `random_state=2`
5. **Model Training** — `SVC(kernel='linear')` from scikit-learn
6. **Evaluation** — Accuracy score, confusion matrix, classification report
7. **Inference** — Single-row prediction example

---

## Model

**Support Vector Machine (Linear Kernel)**

SVM finds the optimal hyperplane that maximally separates the two classes (Approved vs. Denied). The linear kernel works well here because the feature space — after encoding and imputation — is relatively clean and linearly separable.

```python
from sklearn.svm import SVC
model = SVC(kernel='linear')
model.fit(X_train, y_train)
```

---

## Results

| Metric | Score |
|---|---|
| Training Accuracy | ~`0.80` |
| Test Accuracy | ~`0.79` |

> Exact values will appear after running the notebook.

---

## Getting Started

**Prerequisites**
```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

**Run the notebook**
```bash
jupyter notebook loan_svm.ipynb
```

Make sure `train_u6lujuX_CVtuZ9i__1_.csv` is in the same directory as the notebook before running.

---

## Tech Stack

- Python 3.11
- pandas, numpy
- matplotlib, seaborn
- scikit-learn
