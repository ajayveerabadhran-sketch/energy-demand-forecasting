
# Energy Demand Forecasting

## Project Overview
This project focuses on predicting future electricity demand using time series forecasting and machine learning techniques.

The project compares four different models to identify the best-performing approach for energy consumption prediction.

## Dataset
Tetuan City Power Consumption Dataset.

- 52,416 records
- Date and Time
- Temperature
- Humidity
- Wind Speed
- General Diffuse Flows
- Diffuse Flows
- Power Consumption

## Models Used
1. ARIMA
2. SARIMAX
3. XGBoost
4. LSTM (Long Short-Term Memory)

## Model Performance

Reported Mean Absolute Percentage Error (MAPE):

| Model | MAPE |
|---|---:|
| ARIMA | 4.06% |
| SARIMAX | 14.75% |
| XGBoost | 35.06% |
| LSTM | 2.32% |

LSTM achieved the lowest reported MAPE among the four models.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow
- XGBoost
- Jupyter Notebook

## Project Files
- `Univariate_Model_Building.ipynb` – Model development and analysis.
- `Tetuan_City_power_consumption.csv` – Dataset.
- `requirements.txt` – Python dependencies.

## Conclusion
This project demonstrates the application of statistical forecasting and deep learning techniques for electricity demand prediction.
