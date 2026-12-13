# MLNN-Assignment

## Project Overview

This project compares the implementation of Random Forest
and XGBoost classifiers using two generative AI tools:
ChatGPT and Claude.

The project covers data cleaning, exploratory data analysis,
model training, hyperparameter tuning, performance evaluation
and comparison of the two implementations.

## Repository Contents

- ChatGPT submission notebook
- Claude submission notebook
- README.md

## Dataset

The original dataset required to execute both notebooks is:

MLNN_assignment_data_2026A.xlsx

The original dataset contains 776 records and 9 columns.
Following data cleaning, 768 records are retained.

## Execution Environment

Both notebooks are designed to run in Google Colab.

The main Python libraries include:

- pandas
- numpy
- openpyxl
- matplotlib
- seaborn
- scikit-learn 1.6.1
- XGBoost 3.4.1
- scipy

The required installation instructions are included
within the notebooks.

## How to Run the Notebooks

1. Download either submission notebook from this repository.
2. Open Google Colab.
3. Upload the downloaded notebook.
4. Connect to a fresh runtime.
5. Select Runtime > Run all.
6. Upload the original Excel dataset when prompted.
7. Allow all cells to complete execution.

Run each notebook independently using a separate runtime.

Neither notebook requires access to the author's
personal Google Drive or previously saved checkpoints.

## Reproducibility

Both implementations use:

- Random seed: 42
- Stratified 80/20 and 70/30 train-test splits
- Stratified five-fold cross-validation
- Median imputation within machine learning pipelines
- Macro F1 as the primary model selection metric
- Held-out test sets for final performance evaluation

ChatGPT uses GridSearchCV, while Claude uses
RandomizedSearchCV for hyperparameter tuning.

## Generated Outputs

Executing the notebooks generates:

- Data cleaning summaries
- Exploratory data analysis figures
- Model performance comparison tables
- Confusion matrices
- Test-set predictions
- Model training and validation diagnostics

The Claude notebook also generates a ZIP results bundle.

## Reproducibility Verification

Both submission implementations were checked following
portability adjustments, and the original model performance
results were reproduced.

## Academic Purpose

This repository was prepared for the Machine Learning
and Neural Networks individual coursework at the
University of Hertfordshire.
