# Cardiovascular Disease Analysis

Exploratory data analysis, feature engineering and feature selection on health records of 70,000 people, looking at which factors are associated with cardiovascular disease.

## Dataset

`cardio_train.csv` (semicolon-separated): 70,000 rows and 13 columns, with no missing values.
Source: [Cardiovascular Disease dataset on Kaggle](https://www.kaggle.com/datasets/sulianova/cardiovascular-disease-dataset)

| Column | Meaning |
|---|---|
| `id` | Record identifier |
| `age` | Age in days |
| `gender` | Gender (coded 1 or 2) |
| `height`, `weight` | Height (cm), weight (kg) |
| `ap_hi`, `ap_lo` | Systolic and diastolic blood pressure |
| `cholesterol`, `gluc` | 1 = normal, 2 = above normal, 3 = well above normal |
| `smoke`, `alco`, `active` | Smoking, alcohol intake, physical activity (0/1) |
| `cardio` | Target: cardiovascular disease (0/1) |

## Workflow

1. Data inspection: types, missing values, duplicates, summary statistics
2. Visualisation of weight by disease status and of age groups
3. Cleaning: fixing negative systolic values and capping outliers with the IQR method
4. Feature engineering: BMI, age in years, age group, obesity class, blood pressure category
5. Encoding, train/test split (80/20) and scaling
6. Feature selection with ANOVA F-test (`SelectKBest`)

## Key result

On the training data, the three highest-scoring features were:

| Feature | F-score |
|---|---|
| Systolic blood pressure (`ap_hi`) | 13190.80 |
| Hypertension Stage 2 category | 11828.10 |
| Diastolic blood pressure (`ap_lo`) | 8197.78 |

These show association, not causation.

## How to run

1. Download `cardio_train.csv` and place it in the same folder as the notebook.
2. Install the libraries: `pip install -r requirements.txt`
3. Open `Cardiovascular Disease.ipynb` in Jupyter and run all cells.

## Next steps

Train and evaluate classification models such as logistic regression and random forest.
