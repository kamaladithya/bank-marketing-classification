# Bank Marketing Classification

A reproducible scikit-learn project that compares classification models for predicting whether a customer subscribed to a term deposit.

## Project structure

```text
bank-marketing-classification/
├── bank_marketing_classification.ipynb
├── requirements.txt
└── data/
    └── raw/
        └── bank-full.csv   # download separately from UCI
```

## Setup in VS Code

1. Install Python 3 from https://www.python.org/downloads/.
2. Install Visual Studio Code and the Microsoft Python and Jupyter extensions.
3. Open this project folder in VS Code.
4. Open a terminal in VS Code and create a virtual environment:

   ```powershell
   py -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

5. Install dependencies:

   ```powershell
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

6. Download the UCI Bank Marketing dataset from:
   https://archive.ics.uci.edu/dataset/222/bank%2Bmarketing

7. Extract `bank-full.csv` into `data/raw/`.
8. Open `bank_marketing_classification.ipynb`, select the `.venv` Python kernel, and run the notebook from top to bottom.

The notebook also supports the original `bank+marketing.zip` archive if it is placed in `data/raw/`.

## Modelling notes

- Target: `y` (`yes` = 1, `no` = 0).
- `duration` is excluded because it is only known after the call. The model is intended for pre-contact prioritisation.
- Imputation, scaling and one-hot encoding are fitted inside pipelines.
- Models are compared using stratified cross-validation on the training data.
- Hyperparameter tuning uses training data only; the holdout test set is reserved for final evaluation.

## Dataset citation

Moro, S., Rita, P., & Cortez, P. (2014). *Bank Marketing*. UCI Machine Learning Repository. https://doi.org/10.24432/C5K306
