# Heart Disease Classification

Predicting whether a patient has heart disease using the UCI Heart Disease dataset (about 920 rows).

## Steps
- Data cleaning and handling missing values
- Exploratory data analysis (EDA)
- Train/Test split (80/20)
- Preprocessing pipeline (imputation, scaling, encoding)
- Baseline model: Logistic Regression

## Results
Baseline F1 score (5-fold cross-validation): 0.84
- **Best Model:** **Random Forest (Tuned)** via `GridSearchCV` (`max_depth=None`, `min_samples_split=5`, `n_estimators=100`), achieving **F1 = 0.8857**, **Accuracy = 0.8696**, **Precision = 0.8611**, and **Recall = 0.9118** on the test set.

| Model | CV F1 | Accuracy | Precision | Recall | F1 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Random Forest (Tuned)** | 0.8427 | 0.8696 | 0.8611 | 0.9118 | 0.8857 |
| **SVM** | 0.8563 | 0.8424 | 0.8174 | 0.9216 | 0.8664 |
| **Random Forest** | 0.8333 | 0.8478 | 0.8491 | 0.8824 | 0.8654 |
| **Logistic Regression** | 0.8297 | 0.8424 | 0.8411 | 0.8824 | 0.8612 |

## Limitations
- Small dataset with many missing values
- Not suitable for real medical diagnosis

## How to run
1. Install: pip install pandas numpy matplotlib seaborn scikit-learn jupyter
2. Open heart_disease.ipynb and run all cells
