# Hybrid Time-Series Forecasting Model for Indian Inflation

## Overview
This project develops and evaluates a sophisticated hybrid forecasting model to predict India's monthly inflation rate. The model combines classical statistics, machine learning, and deep learning techniques to achieve a more accurate and robust forecast than any single model could alone. The project demonstrates a complete data science workflow, from data cleaning and feature engineering to model comparison and ensemble building.

---

## Methodology
The project followed a multi-layered modeling approach:
1.  **Data Preparation**: Cleaned and aggregated four time-series datasets (CPI, GDP, Crude Oil, USD/INR) into a unified monthly dataset.
2.  **Baseline Model**: Established a performance benchmark using a classical **ARIMA(3, 1, 1)** model after conducting stationarity tests (ADF) and analyzing ACF/PACF plots.
3.  **Advanced Models**: Developed and trained two advanced models to capture non-linear relationships using engineered lagged features:
    * A **Random Forest Regressor**.
    * An **LSTM (Long Short-Term Memory)** neural network.
4.  **Ensemble Model**: Constructed a final **Stacking Ensemble** model that learned the optimal weights to combine the predictions from the three base models, resulting in the most accurate forecast.

---

## Tech Stack
* **Python 3.9+**
* **Pandas**: For data manipulation and cleaning.
* **NumPy**: For numerical operations.
* **Matplotlib / Seaborn**: For data visualization.
* **Statsmodels**: For the ARIMA model.
* **Scikit-learn**: For the Random Forest, Stacking Ensemble (Linear Regression), and data scaling.
* **TensorFlow / Keras**: For the LSTM neural network.

---

## Results
The project successfully demonstrated the superiority of the hybrid ensemble approach. The final model showed a significant improvement in forecast accuracy over the baseline.

| Model                   | RMSE   | % Improvement over Baseline |
|-------------------------|--------|-----------------------------|
| ARIMA (Baseline)        | 1.3822 | ---                         |
| Random Forest           | 1.0560 | 23.6%                       |
| LSTM                    | 0.9655 | 30.1%                       |
| **Stacking Ensemble (Final)** | **0.7220** | **47.8%** |

---

## How to Run
1.  Ensure you have Python and the required libraries installed.
2.  Place the `inflation_data.xlsx` file in the `data/` directory.
3.  Run the `analysis.py` script.