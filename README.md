# Car Price Predictor: Comparative Regression Analysis

Predicting used car prices accurately is essential for buyers, sellers, and online marketplaces. This project applies multiple machine learning regression algorithms to estimate car resale values based on features like age, kilometers driven, fuel type, transmission, and ownership history.

## Features
- Data preprocessing: feature elimination, encoding, and scaling
- Feature engineering: derived `Car_Age` from `Year`
- Comparative analysis of regression algorithms:
  - Linear Regression
  - Decision Tree Regressor
  - Random Forest Regressor
  - AdaBoost Regressor
  - XGBoost Regressor
  - Support Vector Regressor (SVR)
- Model evaluation metrics: MAE, MSE, RMSE, R²
- Hyperparameter tuning for ensemble models

## Dataset
The dataset contains used car sales data with features including:
- Year of manufacture
- Present Price
- Kilometers driven
- Fuel Type
- Seller Type
- Transmission
- Number of Owners
- Selling Price (target variable)

## Usage
1. Open the Jupyter Notebook `Car_Price_Predictor.ipynb` to explore, train, and evaluate models.
2. Use the Python script `car_price_predictor.py` to make predictions on new data.

## Results
- Ensemble models like Random Forest and XGBoost achieved the highest accuracy.
- MAE, MSE, RMSE, and R² were used to compare performance.

## Future Work
- Hyperparameter optimization using Grid Search or Bayesian Optimization
- Incorporating advanced regression models like LightGBM or CatBoost
- Building an interactive web-based prediction tool
- Using SHAP for feature importance visualization

## Technologies
- Python
- pandas, numpy, matplotlib, seaborn
- scikit-learn
- XGBoost


