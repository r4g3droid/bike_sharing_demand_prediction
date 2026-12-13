# Bike Sharing Demand Prediction

## Project Overview

This project uses the UCI Bike Sharing dataset, obtained through Kaggle, to predict the total number of bikes rented during a given hour.

The goal is to compare **Linear Regression** and **Decision Tree Regressor** and evaluate how effectively each model predicts hourly bike rental demand.

## Project Workflow

1. **Data Understanding & Cleaning:** Examine dataset structure, data types, missing values, and duplicates.
2. **Exploratory Data Analysis (EDA):** Explore relationships between bike rentals and time, weather, and environmental features.
3. **Data Preprocessing:** Select relevant features, exclude columns that cause target leakage, and apply OneHotEncoder to categorical features.
4. **Train-Test Split:** Split the chronologically ordered data into 80% training and 20% testing sets using `.iloc`.
5. **Model Training:** Train Linear Regression and Decision Tree Regressor.
6. **Model Evaluation:** Compare models using MAE, RMSE, R², and prediction visualizations.

## Evaluation Metrics

- **MAE:** Average absolute prediction error.
- **RMSE:** Prediction error with greater penalties for larger errors.
- **R² Score:** Proportion of variation in bike rental demand explained by the model.
- **Actual vs. Predicted Plot:** Visual comparison of actual and predicted rental counts.
- **Residual Plot:** Examination of prediction errors and potential patterns.

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Dataset

**Source:** Kaggle (UCI Bike Sharing dataset)

**File:** `hour.csv`

The dataset contains hourly bike rental records from 2011–2012, along with time-related, weather, and environmental features.

The target variable is `cnt`, representing total hourly rentals. The `casual` and `registered` columns are excluded because their sum directly determines the target.

## Project Documentation

- [Detailed Results and Model Comparison](RESULTS.md)
- [Jupyter Notebook](bike_demand.ipynb)
