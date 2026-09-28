# Pima Indians Diabetes Dataset — Final Package

## Source

Smith, J.W., Everhart, J.E., Dickson, W.C., Knowler, W.C., & Johannes, R.S. (1988).
*Using the ADAP learning algorithm to forecast the onset of diabetes mellitus.*
Proceedings of the Symposium on Computer Applications and Medical Care, 261–265.
IEEE Computer Society Press.

Obtained via: https://raw.githubusercontent.com/jbrownlee/Datasets/master/pima-indians-diabetes.data.csv

## Files in this package

| File | Rows | Purpose |
|---|---|---|
| `diabetes_train.csv` | 614 (80%) | **Use for 5-fold CV / hyperparameter tuning** |
| `diabetes_test.csv` | 154 (20%) | **Use only once, for final reported test accuracy** |

## Target and features

Binary classification. `Outcome`: 1 = tested positive for diabetes, 0 = negative.

| Column | Range | Note |
|---|---|---|
| Pregnancies | 0–17 | |
| Glucose | 0–199 | 0 = missing value placeholder |
| BloodPressure | 0–122 | 0 = missing value placeholder |
| SkinThickness | 0–99 | 0 = missing value placeholder |
| Insulin | 0–846 | 0 = missing value placeholder |
| BMI | 0–67.1 | 0 = missing value placeholder |
| DiabetesPedigreeFunction | 0.078–2.42 |
| Age | 21–81 | 
