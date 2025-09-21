# 📈 NVIDIA Stock Price Forecasting – ARIMA, Prophet, and LSTM  

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg) 
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange.svg) 
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-FF6F00.svg) 
![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)

This project performs **time series forecasting** on NVIDIA's historical stock price data, comparing multiple models to predict closing prices and evaluate their performance.  

---

## 📌 Project Overview  
The objective is to analyze NVIDIA's stock trends, build forecasting models using **ARIMA**, **Facebook Prophet**, and **LSTM Neural Networks**, and compare their performance using RMSE, MAE, and R².  

---

## 🔑 Key Steps  
1. **Data Collection:** Web-scraped 3+ years of NVIDIA historical price data.  
2. **Preprocessing:** Checked for stationarity, applied differencing, handled missing values, and created train/test splits.  
3. **Modeling:**  
   - **ARIMA:** Applied on daily returns for better stationarity.  
   - **Facebook Prophet:** Tuned changepoint prior scale and seasonality parameters.  
   - **LSTM:** Implemented with lookback window, scaled data, and bias correction.  
4. **Evaluation:** Compared models using RMSE, MAE, and R² score.  
5. **Visualization:** Created plots for train, test, forecast values, and confidence intervals.  

---

## 📊 Results Summary  

| Model   | RMSE    | MAE    | R²      |
|--------|--------|-------|--------|
| ARIMA  | 25.16 | 20.40 | -0.03 |
| Prophet| 11.77 | 9.50 | 0.50   |
| LSTM   | 7.73  | 6.81  | 0.89  |

**✅ Best Model:** **LSTM** – captured price patterns effectively and provided smoother forecasts.

---

## 🛠️ Tech Stack  
- **Languages:** Python  
- **Libraries:** pandas, numpy, statsmodels, fbprophet, scikit-learn, matplotlib  
- **Deep Learning:** TensorFlow / Keras (for LSTM)  
- **Environment:** Jupyter Notebook  

---

## 🚀 Insights  
- **LSTM** showed superior performance compared to ARIMA and Prophet after bias correction.  
  

## 📂 Project Structure  
```bash
├── data/                # Raw and processed datasets
├── notebooks/           # Jupyter notebooks for analysis & modeling
├── models/              # Saved model files
├── plots/               # Forecast visualization plots
└── README.md            # Project doc
