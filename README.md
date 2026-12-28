# Bike Rental Prediction

## Project Overview
This project uses Machine Learning to predict daily bike rental demand based on historical rental data, weather conditions, seasonal patterns and other factors.

The dataset is collected from the Capital Bikeshare system in Washington, D.C., covering 2011 and 2012.

## Dataset
The project includes two datasets:
- `day.csv` – Daily bike rental records (731 records).
- `hour.csv` – Hourly bike rental records (17,379 records).

### Features Used
- Season
- Year
- Month
- Holiday
- Weekday
- Working Day
- Weather Situation
- Temperature
- Feeling Temperature
- Humidity
- Windspeed

**Target Variable:** `cnt` (Total Bike Rentals)

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook

## Project Workflow
1. Data Cleaning and Preprocessing
2. Exploratory Data Analysis (EDA)
3. Feature Selection
4. Handling Target Leakage
5. Feature Encoding and Scaling
6. Machine Learning Model Building
7. Model Comparison
8. Hyperparameter Tuning using GridSearchCV
9. Model Evaluation
10. Model Saving using Pickle

## Machine Learning Models
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor
- XGBoost Regressor

**Final Model:** Tuned Gradient Boosting Regressor.

### Model Evaluation
The final tuned model achieved:

- RMSE: 1038.23
- MAE: 869.44
- R² Score: 0.6933

## Challenges Faced
- Handling target leakage.
- Understanding seasonal demand patterns.
- Managing correlated features.
- Handling unusual weather observations.
- Using chronological train-test splitting.
- Selecting the best model through comparison and hyperparameter tuning.

## Project Files
- `Bike_rental.ipynb` – Complete analysis and model development.
- `bike_rental_model.pkl` – Saved trained model pipeline.
- `day.csv` – Daily rental dataset.
- `hour.csv` – Hourly rental dataset.

## Conclusion
This project demonstrates how Machine Learning can help predict bike rental demand by analysing historical rental patterns, weather conditions and seasonal trends. It can support better bike availability and resource planning.
