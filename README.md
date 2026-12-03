# House Price Prediction

## About the Project

This project focuses on predicting house prices based on different property features. The main goal is to understand how factors such as house area, quality, garage, basement, and other features influence the selling price of a house.

## Dataset

The project uses two datasets:

- `train.csv` – Contains the training data along with house sale prices.
- `test.csv` – Contains the data used to generate price predictions.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- SciPy
- Missingno
- Scikit-learn
- XGBoost

## Project Steps

- Loaded and explored the training and testing datasets.
- Performed exploratory data analysis using graphs and visualizations.
- Checked missing values and feature correlations.
- Applied log transformation to the target variable to reduce skewness.
- Handled missing values and removed features with excessive missing data.
- Created new features such as total area, total bathrooms, and other property-related indicators.
- Applied transformations to numerical features.
- Converted categorical features using one-hot encoding.
- Split the training data into training and validation sets.
- Built and evaluated different regression models.

## Models Used

- Lasso Regression
- Ridge Regression
- XGBoost Regressor

## Evaluation Metrics

- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)

## Results

The models were evaluated using the validation dataset. The notebook uses the Ridge Regression model to generate house price predictions and saves them in `result_ridge.csv`.

## Conclusion

This project gave me practical experience in regression, feature engineering, handling missing data, and comparing different machine learning models for predicting house prices.
