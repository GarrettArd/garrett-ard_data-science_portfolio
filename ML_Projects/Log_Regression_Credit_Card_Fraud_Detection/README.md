# Credit Card Fraud Detection

This project uses machine learning to detect fraudulent credit card transactions. The notebook walks through the full workflow of loading the dataset, exploring the data, balancing the classes with undersampling, training a Logistic Regression model, and evaluating model performance.

## Project Overview

Credit card fraud detection is a classification problem where the goal is to identify whether a transaction is legitimate or fraudulent.

Because fraudulent transactions are rare compared to normal transactions, the dataset is highly imbalanced. To address this, the project uses an undersampling technique to create a balanced training dataset.

## Tools & Libraries

* Python
* Pandas
* NumPy
* Scikit-learn

## Machine Learning Workflow

1. Import dependencies
2. Load and inspect the dataset
3. Explore class distribution
4. Separate legitimate and fraudulent transactions
5. Perform undersampling to balance the dataset
6. Split the data into training and testing sets
7. Train a Logistic Regression model
8. Evaluate model accuracy on training and test data

## Model Used

* Logistic Regression

## Dataset

The dataset contains credit card transactions labeled as:

* `0` → Legitimate transaction
* `1` → Fraudulent transaction

## Results

The model was evaluated using accuracy scores on both training and testing data.

## How to Run

1. Clone the repository
2. Install the required libraries
3. Open the Jupyter Notebook
4. Run the notebook cells in order

```bash
pip install pandas numpy scikit-learn
```

## File

* `Credit_Card_Fraud_Detection_Project.ipynb`

## Future Improvements

* Try additional machine learning models
* Use SMOTE instead of undersampling
* Evaluate using precision, recall, and F1-score
* Build visualizations for transaction analysis
