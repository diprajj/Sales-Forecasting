# 🛒 Sales Forecasting Project

This project focuses on predicting future sales using machine learning models and time series forecasting methods.  

## 📌 Objective
To analyze past sales data, identify patterns, and forecast future demand with higher accuracy.

## 📊 Approach
1. **Data Preprocessing:** Cleaned missing values, handled outliers, and feature engineered time-based variables.
2. **Exploratory Data Analysis (EDA):** Visualized trends and seasonality using Matplotlib/Seaborn.
3. **Model Building:** Applied multiple regression and time-series models:
   - Linear Regression
   - Random Forest Regressor
   - Gradient Boosting Regressor
   - ARIMA, SARIMA, and Prophet models
4. **Model Evaluation:** Compared models based on RMSE and chose the best-performing one.

## 🛠 Tech Stack
- Python (Pandas, NumPy, Matplotlib, Seaborn, SciPy)
- scikit-learn
- statsmodels / Prophet for time series

## 🚀 Setup
```bash
pip install -r requirements.txt
jupyter notebook PRJ_Sales_Forecasting.ipynb
```

## 📈 Results
- Achieved a **12% improvement in prediction accuracy** compared to baseline.
- Prophet and ensemble methods provided the most robust results.
