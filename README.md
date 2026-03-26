# 🏥 Healthcare Demand Forecasting using Time Series Analysis

## 📌 Project Overview
This project analyzes and forecasts COVID-19 healthcare demand in India using time series econometric techniques. The aim is to identify trends, patterns, and fluctuations in daily cases and provide actionable insights for healthcare planning.

---

## 🎯 Objectives
- Analyze time series data of COVID-19 cases
- Identify trends, seasonality, and volatility
- Apply smoothing techniques (Moving Average)
- Perform stationarity testing (ADF Test)
- Build ARIMA model for forecasting
- Develop an interactive Power BI dashboard

---

## 📊 Dataset
- Source: Kaggle COVID-19 Dataset  
- Data includes:
  - Observation Date  
  - Country/Region  
  - Confirmed Cases  
  - Deaths  
  - Recovered  

- Data filtered for **India** and aggregated at daily level.

---

## ⚙️ Methodology

### 🔹 Data Preprocessing
- Converted date format
- Filtered for India
- Aggregated daily data
- Converted cumulative cases to daily cases

### 🔹 Time Series Analysis
- Moving Average smoothing
- Exponential Smoothing
- Time Series Decomposition

### 🔹 Stationarity
- Augmented Dickey-Fuller (ADF) Test
- Differencing applied

### 🔹 Modeling
- ARIMA (AutoRegressive Integrated Moving Average)
- Model selection using ACF & PACF
- Forecasting future cases

---

## 📈 Dashboard Features (Power BI)
- KPI Cards (Total, Average, Peak cases)
- Daily Cases Trend
- Moving Average (7-day smoothing)
- Monthly Trend Analysis
- Weekly Distribution
- Interactive Date Slicer

---

## 📷 Dashboard Preview
c:\Users\priyam\Downloads\Healthcare-Demand-Forecasting\images\dashboard.png

---

## 📁 Project Structure
Healthcare-Demand-Forecasting/
│
├── data/ # Dataset
├── notebooks/ # Jupyter Notebook
├── dashboard/ # Power BI file
├── report/ # Project report (PDF)
├── images/ # Dashboard screenshots
└── README.md

---

## 🔍 Key Insights
- COVID cases showed strong wave patterns
- Daily data exhibited high volatility
- Moving averages revealed underlying trends
- Forecasting helps in proactive healthcare planning

---

## 🚀 Tools & Technologies
- Python (Pandas, NumPy, Statsmodels)
- Power BI
- Excel
- GitHub

---

## 📌 Conclusion
This project demonstrates how time series analysis can be used to forecast healthcare demand and support data-driven decision-making.

---

## 🔮 Future Scope
- Apply Machine Learning models (LSTM, XGBoost)
- Include hospital-level data
- Add external factors (policy, vaccination)

---

## 👨‍💻 Author
**Priyam Raj**  
BBE | Data Analytics Enthusiast  

---
