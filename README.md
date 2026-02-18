# 📈 Apple Stock Forecast

## 📌 Project Overview
This project focuses on predicting and analyzing the Adjusted Close (Adj Close) price of Apple Inc. (AAPL) stock using historical time-series data. The goal is to support long-term investment decisions through statistical and deep learning models.

---

## 🎯 Business Objective
To forecast Apple’s stock prices using historical market data and evaluate model performance using RMSE, selecting the best-performing model objectively.

---

## 📊 Dataset Information
- Company: Apple Inc. (AAPL)
- Records: 2011 rows
- Features: 7 columns
- Each row represents one trading day

### Features Description
- Date – Trading date  
- Open – Opening price  
- High – Highest price of the day  
- Low – Lowest price of the day  
- Close – Closing price  
- Adj Close – Adjusted closing price (dividends & splits)  
- Volume – Number of shares traded  

---

## 🔎 Exploratory Data Analysis (EDA)
- No missing values or duplicates found
- Converted Date column to datetime format
- Data sorted chronologically
- Strong long-term upward trend observed
- Moving averages (50-day & 200-day) confirm bullish trend
- Daily returns show normal volatility with occasional spikes
- High correlation among price-related features

---

## ⚙️ Feature Engineering
- Lag features (previous day prices)
- Rolling mean (trend detection)
- Rolling standard deviation (volatility)
- Daily returns & log returns
- Momentum indicators

Purpose: To capture trend, volatility, and time dependency for better forecasting.

---

## 🤖 Model Building
- Time-series split (80% train, 20% test)
- No random shuffling to avoid data leakage
- Compared Naive Baseline and LSTM model
- Evaluated using RMSE
- Best model selected based on lowest RMSE

---

## 🚀 Deployment
The best-performing model was saved after evaluation and prepared for deployment.

---

## ⚠️ Challenges Faced
- Handling non-stationary data
- Managing volatility and market shocks
- Feature redundancy due to high correlation
- Data scaling for stable LSTM training

---

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- TensorFlow / Keras

---

## 📂 Project Structure

Apple-Stock-Forecast/
│
├── data/                # Dataset files
├── notebook/            # Jupyter notebooks (EDA & modeling)
├── app.py               # Main application script
├── requirements.txt     # Project dependencies
└── README.md            # Project documentation

---

## 📌 Key Insight
Apple stock demonstrates sustained long-term growth with normal market volatility, making it suitable for long-term investment strategies.

---

## 👨‍💻 Developed by  
**Aniket Vilas Patil**  
MCA Student | Aspiring Data Analyst & Data Scientist  
Skilled in Python, SQL, Power BI, and Machine Learning
