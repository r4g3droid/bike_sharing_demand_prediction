# Bike Sharing Demand Prediction

## Project Overview

This project uses the UCI Bike Sharing dataset, obtained through Kaggle, to predict the total number of bikes rented during a given hour.

The primary objective is to compare the performance of two machine learning regression algorithms, **Linear Regression** and **Decision Tree Regressor**, and determine how effectively each model predicts hourly bike rental demand.

## Project Workflow

1. **Dataset Understanding:** Examine the dataset dimensions, columns, data types, and feature descriptions.
2. **Data Cleaning:** Inspect the dataset for missing values, duplicate records, and potential data quality issues.
3. **Exploratory Data Analysis (EDA):** Explore the relationships between hourly bike rentals and time-related, weather, and environmental features.
4. **Data Preprocessing:** Select relevant features, prepare the target variable, and organize the data for regression.
5. **Train-Test Split:** Divide the data chronologically into training and testing sets to evaluate model performance on future, unseen data.
6. **Model Training:** Train two regression models:
   - Linear Regression
   - Decision Tree Regressor
7. **Model Evaluation:** Evaluate and compare both models using regression metrics, actual vs. predicted plots, and residual visualizations.

## Evaluation Metrics

- **Mean Absolute Error (MAE):** Measures the average absolute difference between actual and predicted bike rental counts.
- **Root Mean Squared Error (RMSE):** Measures prediction error while penalizing larger errors more heavily.
- **R² Score:** Measures how much of the variation in hourly bike rental demand is explained by the model.
- **Actual vs. Predicted Plot:** Compares predicted rental counts against actual rental counts.
- **Residual Plot:** Examines prediction errors to identify patterns and potential model limitations.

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

The dataset contains hourly bike rental records from 2011–2012, along with time-related, weather, and environmental features. The target variable, `cnt`, represents the total number of bikes rented during each hour.

The `casual` and `registered` columns are excluded from model training because their sum directly determines the target variable.

## Project Goal

Compare Linear Regression and Decision Tree Regressor using the same dataset, selected features, and chronological train-test split to determine which model performs better at predicting hourly bike rental demand.


