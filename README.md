
# Drug Classification with a Decision Tree

A beginner machine learning project that predicts which drug a patient takes, based on basic patient information.

## Dataset

200 rows, 7 columns, no missing values.

| Column | Description |
|---|---|
| Age | Patient age |
| Sex | F or M |
| BP | Blood pressure: LOW, NORMAL, HIGH |
| Cholesterol | Cholesterol level |
| Na | Sodium value |
| K | Potassium value |
| Drug | **Target**: drugA, drugB, drugC, drugX, drugY |

## Method

1. Data exploration and visualization
2. One-hot encoding of the text columns
3. Stratified train/test split (160 / 40)
4. Decision tree, with `max_depth` chosen by 5-fold cross-validation
5. Evaluation on the test set

## Results

Test accuracy: **0.775** (31 of 40 patients)

| Drug | Precision | Recall | F1-score | Test patients |
|---|---|---|---|---|
| drugA | 0.44 | 0.80 | 0.57 | 5 |
| drugB | 1.00 | 0.33 | 0.50 | 3 |
| drugC | 0.67 | 0.67 | 0.67 | 3 |
| drugX | 0.90 | 0.82 | 0.86 | 11 |
| drugY | 0.88 | 0.83 | 0.86 | 18 |

The model does best on drugX and drugY. Scores for drugA, drugB and drugC are weaker and based on very few test patients, so they are uncertain.

## How to run

```bash
python -m pip install notebook pandas scikit-learn matplotlib
python -m notebook
```

Open the notebook and run all cells. The CSV file must be in the same folder.

## Possible improvements

- Add a sodium-to-potassium ratio feature
- Compare with Random Forest and Logistic Regression
- Collect more data for the rare classes
