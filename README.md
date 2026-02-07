 **Stock Price Modeling Using AR & MA Models**

 
 **Project Overview**
 

This project focuses on modeling and analyzing short-term stock price behavior using Autoregressive (AR) and Moving Average (MA) models, with an extension to the ARMA model. Traditional trend-based analysis often fails to capture temporal dependencies in financial time-series data. This project demonstrates how historical prices and past forecast errors can be leveraged to build effective predictive models.

The project uses 10 years of Google (Alphabet Inc.) stock price data to study time-series characteristics, select optimal lag values, evaluate model performance, and generate short-term forecasts.


 **Objectives**
 

Analyze historical stock price movements

Test and enforce stationarity in time-series data

Build and compare AR, MA, and ARMA models

Select optimal lag values using ACF and PACF plots

Evaluate models using AIC, BIC, and residual diagnostics

Generate short-term stock price forecasts


 **Dataset**
 

Source: Google (Alphabet Inc.) stock data

Period: 2013 – 2023 (10 years)

Frequency: Daily (Business Days)

Key Column Used: Adj Close (Adjusted Closing Price)

Columns Description

Date: Trading date

Open: Opening price

High: Highest price of the day

Low: Lowest price of the day

Close: Closing price

Adj Close: Adjusted closing price (used for modeling)

Volume: Number of shares traded


**Technologies Used**


Python

Pandas

Statsmodels

Matplotlib

Scikit-learn

Jupyter Notebook



 **Project Workflow**
 

Load and clean stock price data

Visualize historical price trends

Time series decomposition was performed to analyze the underlying components of the stock price series. 

Perform stationarity testing using ADF test

Apply differencing to achieve stationarity

Identify optimal lag values using ACF & PACF

Build AR model

Build MA model

Build ARMA model

Compare models using AIC & BIC

Validate models using residual diagnostics

Generate short-term forecasts


 **Models Implemented**
 

Autoregressive (AR) Model

Moving Average (MA) Model

Autoregressive Moving Average (ARMA) Model


 **Model Evaluation Metrics**
 

Augmented Dickey-Fuller (ADF) Test

Akaike Information Criterion (AIC)

Bayesian Information Criterion (BIC)

Residual Autocorrelation Analysis


 **Results**

The original stock price series was non-stationary

First-order differencing achieved stationarity

ARMA model outperformed AR and MA models

Residual diagnostics confirmed model adequacy

Short-term forecasts were successfully generated

 **Conclusion**
This project demonstrates the effectiveness of AR and MA models in capturing temporal dependencies in financial time-series data. 
Proper stationarity enforcement, lag selection using ACF and PACF plots, and rigorous diagnostic evaluation are essential for building reliable forecasting models. 
The ARMA model showed superior performance, making it suitable for short-term stock price prediction.


 **Future Enhancements**

Implement ARIMA and SARIMA models

Incorporate volatility modeling using GARCH

Apply deep learning models such as LSTM

Extend forecasting horizon with confidence intervals


**How to Run the Project**

Install required libraries:


**pip install pandas matplotlib statsmodels scikit-learn**


1.Open the Jupyter Notebook

2.Place the Google stock CSV file in the project directory

3.Run all cells sequentially



**Author**

KrishnaKumar
Computer Science Engineering Student
Sri Krishna College of Technology
