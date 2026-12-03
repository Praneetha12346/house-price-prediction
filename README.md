# House Price Prediction

## Project Overview
This project focuses on predicting house prices using machine learning techniques. It uses the **House Prices – Advanced Regression Techniques** dataset from Kaggle.

The goal is to analyze housing features, preprocess the data, train regression models, and predict house sale prices.

## Dataset
**Source:** [Kaggle – House Prices: Advanced Regression Techniques](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data)

The dataset contains:
- `train.csv` – Training data with house features and sale prices.
- `test.csv` – Test data without sale prices.
- `data_description.txt` – Description of the dataset features.

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- SciPy

## Project Workflow

1. Imported the required Python libraries.
2. Loaded and explored the dataset.
3. Analyzed missing values and handled them.
4. Performed exploratory data analysis (EDA).
5. Visualized relationships between features and sale prices.
6. Identified and removed outliers.
7. Applied logarithmic transformation to the target variable.
8. Performed feature engineering.
9. Handled skewed numerical features.
10. Applied one-hot encoding to categorical variables.
11. Split the data into training and testing sets.
12. Trained and evaluated three regression models:
    - Lasso Regression
    - Ridge Regression
    - XGBoost Regressor
13. Generated house price predictions using Ridge Regression.
14. Exported the predictions to a CSV file.

## Model Evaluation

The models were evaluated using:
- Root Mean Squared Error (RMSE)
- Mean Squared Error (MSE)
- Mean Absolute Error (MAE)

**Final model selected:** Ridge Regression

Ridge Regression achieved a test RMSE of approximately **0.1135**, compared with 0.1626 for Lasso and 0.1232 for XGBoost.

## Output

The final predictions are saved in:

`result_ridge.csv`

The output file contains two columns:

- `Id` – House identification number.
- `SalePrice` – Predicted house sale price.

## How to Run

1. Download the project notebook.
2. Open it using Google Colab.
3. Download the Kaggle dataset.
4. Upload `train.csv`, `test.csv`, and `data_description.txt` to Colab.
5. Run the notebook cells in order.
6. The final prediction file will be generated as `result_ridge.csv`.

## Conclusion

This project demonstrates the application of machine learning in real estate price prediction. Through data preprocessing, exploratory data analysis, feature engineering, and regression modeling, Ridge Regression was selected as the final model based on its test performance.

---

**Project:** House Price Prediction  
**Platform:** Google Colab  
**Dataset:** Kaggle – House Prices: Advanced Regression Techniques
