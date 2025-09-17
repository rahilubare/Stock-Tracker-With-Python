# 🚀 Stock Analyzer Pro

An interactive **Streamlit-based web application** for **stock market analysis, forecasting, and portfolio evaluation**.  
It combines **machine learning models**, **technical indicators**, and **portfolio visualization** in a sleek **dark-themed dashboard**.  

✅ Powered by [Yahoo Finance](https://pypi.org/project/yfinance/)  
⚡ Built with Streamlit, Plotly, TensorFlow, and Scikit-learn  

---

## ✨ Features

### 📈 Price Prediction
- Forecast stock prices using:
  - **LSTM (Deep Learning)** for time-series prediction.
  - **Linear Regression** as a simple baseline.
- Adjustable **prediction horizon (1–30 days)**.
- Interactive charts for historical and predicted prices.

### 📊 Technical Analysis
- Built-in indicators:
  - SMA (20, 50), EMA (12, 26).
  - MACD + Signal Line + Histogram.
  - RSI with overbought/oversold levels.
- Candlestick chart with overlays and subplots.

### 💼 Portfolio Analyzer
- Upload your portfolio (`portfolio.csv`) with columns:
  - `Ticker` → stock symbol.
  - `Shares` → number of shares.
- Auto-fetches live stock data.
- Calculates **market value & allocation (%)**.
- Displays **interactive pie chart** and **portfolio total value**.

---

## 🛠️ Tech Stack
- **Frontend/UI**: Streamlit (with custom dark theme)
- **Data Source**: Yahoo Finance via `yfinance`
- **Visualization**: Plotly (candlesticks, pie charts, indicators)
- **Machine Learning**:  
  - LSTM (Keras, TensorFlow)  
  - Linear Regression (Scikit-learn)  
- **Data Handling**: Pandas, NumPy

---

## 📂 Installation

Clone this repo and install dependencies:

```bash
git clone https://github.com/your-username/stock-analyzer-pro.git
cd stock-analyzer-pro

# Create virtual environment (optional but recommended)
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
