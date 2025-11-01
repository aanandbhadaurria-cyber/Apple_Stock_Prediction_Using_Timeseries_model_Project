# 🍎 Apple Stock Price Prediction using Time Series Models

This project predicts **Apple Inc. (AAPL)** stock prices using historical data and advanced time series forecasting techniques.  
Multiple models such as **ARIMA, SARIMA, SARIMAX, XGBoost, LGBM, VAR, LSTM, and Prophet** were tested —  
and **Prophet** provided the most accurate results, which was later deployed using **Streamlit** for interactive visualization.

---

## 📊 Dataset

- **File:** `apple_stock_price_dataset.xlsx`  
- **Source:** Historical Apple stock data (collected from Yahoo Finance)  
- The dataset contains daily stock prices including *Open, High, Low, Close, and Volume* values.

---

## ⚙️ Technologies & Libraries Used

- Python  
- Pandas, NumPy  
- scikit-learn  
- Plotly  
- Streamlit  
- Prophet (for time series forecasting)  
- Matplotlib / Seaborn  
- XGBoost, LightGBM, LSTM (for model comparison)

---

## 🧠 Models Implemented

| Model Type | Description |
|-------------|--------------|
| **ARIMA / SARIMA / SARIMAX** | Traditional statistical time series models |
| **XGBoost & LGBM** | Machine learning-based regressors |
| **VAR** | Vector AutoRegression for multivariate data |
| **LSTM** | Deep learning sequential model |
| **Prophet** | Additive model by Facebook for time series forecasting (final deployed model) |

---

## 🚀 Streamlit App Overview

An interactive web app built with **Streamlit** allows users to:
- Visualize Apple’s historical stock trends  
- Select prediction periods  
- View Prophet model’s forecasted results with confidence intervals  
- Display interactive Plotly charts  

To run the app locally:

```bash
pip install -r requirements.txt
streamlit run app.py
