# 📈 Advanced Stock Forecasting (RNN, LSTM, GRU, BiLSTM, Attention)

An advanced deep learning project comparing five sequence models for stock price prediction using Tesla (TSLA) data, built with TensorFlow/Keras. This is the second project in the Stock Market Prediction series.

---

## 🎯 Objective
- Implement and compare five sequence models on real stock data
- Evaluate using RMSE and MAE
- Understand the strengths of GRU, BiLSTM, and Attention over basic RNN/LSTM

---

## 📂 Project Structure
```
advanced-stock-forecasting-gru-bilstm-attention/
│
├── Advanced_Stock_Sequence_Models.ipynb    # Main Jupyter Notebook
└── README.md
```

---

## 📊 Dataset
- **Stock:** Tesla Inc. (TSLA) — Yahoo Finance via `yfinance`
- **Range:** 2017 – Present
- **Target:** Close Price
- **Lookback Window:** 30 days

---

## 🔧 Tech Stack
- Python 3.10
- TensorFlow / Keras
- NumPy, Pandas
- Scikit-learn (MinMaxScaler)
- Matplotlib
- yfinance

---

## 🧠 Models Compared

| Model | Description |
|-------|-------------|
| Simple RNN | Baseline recurrent model (64 units) |
| LSTM | Long Short-Term Memory (64 units) |
| GRU | Gated Recurrent Unit (64 units) |
| Bidirectional LSTM | Processes sequence forward + backward |
| LSTM + Attention | Self-Attention with Layer Normalization |

---

## 📉 Results

| Model | RMSE | MAE |
|-------|------|-----|
| BiLSTM | 0.027269 | 0.020358 |
| Simple RNN | 0.027594 | 0.020520 |
| LSTM | 0.027797 | 0.020672 |
| GRU | 0.028165 | 0.021017 |
| LSTM + Attention | 0.121046 | 0.097113 |


---
## 💡 Conceptual Questions Covered
1. What is the vanishing gradient problem?
2. Why does LSTM handle long-term dependency better than SimpleRNN?
3. Difference between GRU and LSTM?
4. Why does Attention help in sequence modeling?

---

## 🚀 How to Run

**Option 1 — Google Colab (Recommended)**

Simply open the notebook in Google Colab and run all cells.

**Option 2 — Local**

1. Clone the repository
```bash
git clone https://github.com/Theahmadyousaf/advanced-stock-forecasting-gru-bilstm-attention.git
cd advanced-stock-forecasting-gru-bilstm-attention
```

2. Install dependencies
```bash
pip install tensorflow keras numpy pandas matplotlib scikit-learn yfinance
```

3. Launch Jupyter Notebook
```bash
jupyter notebook Advanced_Stock_Sequence_Models.ipynb
```

---

## 🔗 Related Project
- [Project 1 — Stock Price Prediction using RNN, LSTM & Attention](https://github.com/TheAhmadYousaf/stock-price-prediction-rnn-lstm)

---

## 👤 Author
Ahmad Yousaf
BS Artificial Intelligence
