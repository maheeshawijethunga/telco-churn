# Telco Customer Churn Prediction

CM2604 Machine Learning coursework on predicting customer churn using K-Nearest Neighbours, Logistic Regression, and Random Forest.

## Dataset

Download the [Telco Customer Churn dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) and place `WA_Fn-UseC_-Telco-Customer-Churn.csv` inside the `data/` folder.

## Run the notebook

1. Install the packages with `pip install -r requirements.txt`.
2. Open `Run_Telco_Churn.ipynb` in VS Code.
3. Select the Python environment where you installed the packages.
4. Click **Run All**.

## Evaluation

The notebook uses a stratified 80:20 split and five-fold stratified cross-validation. Models and hyperparameters are selected by mean training cross-validation ROC AUC. Baseline and tuned versions of all three models are evaluated on the same held-out test set.

The notebook also compares the selected model's default decision rule with a candidate threshold derived from training predictions and audits subgroup recall and false-positive rates.