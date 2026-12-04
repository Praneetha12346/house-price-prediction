# House Price Prediction

## Project Overview
This project predicts residential house sale prices using property-related features from the Ames Housing dataset. It applies regression techniques and compares Lasso Regression, Ridge Regression, and XGBoost Regressor.

## Objectives
- Explore housing data and identify relationships between property features and sale prices.
- Handle missing values and outliers.
- Perform feature engineering and transform numerical and categorical features.
- Train and evaluate regression models.
- Generate house price predictions using the Ridge Regression model.

## Technologies Used
- Python
- Google Colab / Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- SciPy
- Missingno
- Scikit-learn
- XGBoost

## Dataset Files
Place the following files in the notebook's working directory (in Google Colab, the notebook currently reads them from `/content/`):
- `train.csv` — training dataset containing the `SalePrice` target.
- `test.csv` — testing dataset for final predictions.
- `data_description.txt` — feature descriptions used during data exploration.

The notebook expects these files to be available at:
- `/content/train.csv`
- `/content/test.csv`
- `/content/data_description.txt`

## Workflow
1. Load and inspect the training and testing datasets.
2. Perform exploratory data analysis, including distributions, missing-value analysis, correlations, and visualizations.
3. Remove selected outliers based on `GrLivArea`.
4. Apply a log transformation to `SalePrice`.
5. Combine training and testing features for preprocessing.
6. Handle missing values, remove features with excessive missing values, and create additional features.
7. Transform skewed numerical features and one-hot encode categorical features.
8. Split the labeled training data into training and validation subsets.
9. Train and evaluate Lasso, Ridge, and XGBoost regression models using MSE, RMSE, and MAE.
10. Use Ridge Regression to predict prices for the separate test dataset and reverse the log transformation.

## Model Evaluation
The saved notebook outputs report the following validation results:

| Model | Test RMSE | Test MAE |
|---|---:|---:|
| Lasso Regression | 0.16257 | 0.12014 |
| Ridge Regression | 0.11352 | 0.08088 |
| XGBoost Regressor | 0.12321 | 0.09079 |

Ridge Regression achieved the lowest validation RMSE and MAE among the three models in the recorded run.

## Output
The notebook saves the final predictions to:

`result_ridge.csv`

The CSV contains:
- `Id` — test record identifier.
- `SalePrice` — predicted house sale price on the original price scale.

## How to Run
1. Open `House_Price_Prediction_Task_2.ipynb` in Google Colab.
2. Upload `train.csv`, `test.csv`, and `data_description.txt` to `/content/`.
3. Run the notebook cells from top to bottom.
4. After successful execution, locate `result_ridge.csv` in the Colab Files panel.

## Notes
- The reported metrics are from the notebook's saved outputs and are measured on the validation split, not the separate competition test dataset.
- The notebook uses the trained Ridge Regression model for the final test-set predictions.
