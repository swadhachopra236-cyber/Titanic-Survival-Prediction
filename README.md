# Titanic Survival Prediction

## Project Overview
This machine learning project predicts whether a passenger survived the Titanic disaster.

## Dataset
- Source: Kaggle Titanic Dataset
- Rows: 891
- Features:
  - Pclass
  - Sex
  - Age
  - SibSp
  - Parch
  - Fare
  - Embarked

## Data Preprocessing
- Filled missing Age values using median
- Filled missing Embarked values using mode
- Dropped Cabin column
- Encoded categorical features using LabelEncoder

## Model Used
- Random Forest Classifier

## Results
- Accuracy: 82.12%

## Evaluation Metrics
- Accuracy
- Confusion Matrix
- Classification Report

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-Learn
- Matplotlib
- Jupyter Notebook