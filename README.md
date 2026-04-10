# Predicting-Titanic-Survivors

## Overview
A machine learning model that predicts whether a passenger survived the Titanic disaster based on features such as age, sex, ticket class, and more.

## Key Insights
- Female passengers had a significantly higher survival rate than males.
- First-class passengers were more likely to survive than lower classes.
- Smaller families had better survival chances compared to larger ones.

## Dataset Features
- PassengerId: Unique identifier
- Pclass: Ticket class
- Name: Passenger name
- Sex: Gender
- Age: Age in years
- SibSp: Number of siblings/spouses aboard
- Parch: Number of parents/children aboard
- Ticket: Ticket number
- Fare: Passenger fare
- Cabin: Cabin number
- Embarked: Port of embarkation

## Repository Structure
- `data/`: Raw dataset files
- `notebooks/`: Titanic survival prediction notebook
- `outputs/`: Final prediction file

## Methodology
1. Data preprocessing, encoding, and missing value imputation.
2. Model baseline testing (Logistic Regression, XGBoost, Random Forest).
3. Final selection of Random Forest based on cross-validation metrics.
4. Hyperparameter tuning via GridSearchCV.

## Baseline Results
* Accuracy: 75.84%
* Precision: 67.11%
* Recall: 73.91%
* True Positives: 51
* True Negatives: 84
* False Positives: 25
* False Negatives: 18

## Future Work
* Advanced feature engineering.
* Evaluation of the GridSearch optimized model.
