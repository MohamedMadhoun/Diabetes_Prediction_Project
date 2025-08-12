# Diabetes Prediction Project

**Author:** Mohammed Al-Madhoun

## Overview

This is a data science project aimed at predicting the likelihood of diabetes based on a set of health variables. The project utilizes a dataset containing various medical information and applies machine learning techniques to build an effective classification model.

## Libraries Used

- `matplotlib.pyplot`
- `pandas`
- `numpy`
- `seaborn`
- `sklearn.model_selection`
- `sklearn.pipeline`
- `sklearn.preprocessing`
- `sklearn.impute`
- `sklearn.compose`
- `sklearn.metrics`
- `imblearn.over_sampling`
- `imblearn.pipeline`
- `sklearn.linear_model`
- `sklearn.ensemble`


### Data Cleaning

- Missing values in several columns were handled.
- Incorrect data types were corrected.
- Duplicate rows were removed.
- Inconsistent categorical values were standardized.

## Exploratory Data Analysis (EDA)

Exploratory data analysis was performed to understand data distribution and relationships between variables. Visualizations such as bar plots and box plots were used to illustrate the distribution of outcome classes and glucose levels.

## Data Modeling

- Data was split into training and testing sets.
- A preprocessing pipeline was created for numerical and categorical data.
- `SMOTE` was used to handle class imbalance in the dataset.
- A logistic regression model was built and trained.

## Evaluation

The model's performance was evaluated using various classification metrics such as the classification report and confusion matrix.


## Ethical and Medical Considerations

This project is for educational purposes only; it should not be used to provide medical diagnoses or make treatment decisions. Collaboration with doctors and experts is essential when working on medical systems.
