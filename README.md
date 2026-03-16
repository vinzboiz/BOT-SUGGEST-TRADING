# 📈 BotTrading – VN Stock Signal Assistant

> A Python desktop application for analysing Vietnamese stock data and generating AI‑based BUY/SELL signals — built with PyQt, XGBoost and MongoDB, with a login screen, candlestick charts, email alerts and trade history.

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python)](https://www.python.org/)
[![PyQt5](https://img.shields.io/badge/PyQt5-Desktop%20UI-41CD52?logo=qt)](https://doc.qt.io/qtforpython/)
[![MongoDB](https://img.shields.io/badge/MongoDB-6+-47A248?logo=mongodb)](https://www.mongodb.com/)
[![XGBoost](https://img.shields.io/badge/XGBoost-ML_Model-FF9900)](https://xgboost.readthedocs.io/)
[![vnstock](https://img.shields.io/badge/vnstock-VN_Stocks-0052CC)](https://pypi.org/project/vnstock/)

---

## 📋 Table of Contents

- [Quick Start](#-quick-start)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Detailed Setup](#-detailed-setup)
- [Environment Variables](#-environment-variables)
- [Project Structure](#-project-structure)
- [Scripts](#-scripts)
- [Common Issues](#-common-issues)
- [Contributing](#-contributing)
- [License & Contact](#-license--contact)

---

## 🚀 Quick Start

Requires **Python 3.10+** and **MongoDB** running locally.

```bash
# From repository root
cd "BOT TRADING"
cd BotTrading

python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Linux/macOS

pip install -r requirements.txt

# Run the desktop app
python main.py
```

All main source code lives inside the `BotTrading/` folder.

---

## ✨ Features

| Area | Description |
|------|-------------|
| **Data collection** | Fetches Vietnamese stock historical data via `vnstock`, stores it as CSV in `BotTrading/data/`, merges with existing data and removes duplicates by date. |
| **Technical indicators** | Computes RSI, MACD, EMA(10/50), Bollinger Bands, percent price change, high–low range and open–close range for each bar. |
| **AI training** | `train_model.py` trains an XGBoost classifier with 3 labels (Hold / Medium Buy / Strong Buy) based on 20‑bar windows and future price movement over the next 15–30 days, using SMOTE to balance labels. |
| **Signal prediction** | `predict_by_model.py` generates `predict_result.csv` and `top_strong_signals_predict.csv` with probabilities for Hold / Buy Medium / Buy Strong plus a recommended action. |
| **PyQt desktop UI** | `main.py` opens the login window and then the main screen with candlestick chart, account info and trade history. |
| **Trade history** | Stores BUY/SELL signals in MongoDB and displays them per user with profit % and sell reasons. |
| **Email alerts** | Sends OTP on registration and BUY/SELL/No‑Signal notifications to the current user via Gmail SMTP. |

---

## 🛠 Tech Stack

| Layer | Technologies |
|-------|--------------|
| **Application** | Python 3.10+, PyQt5, PyQtWebEngine |
| **Stock data** | `vnstock`, `vnstock_ezchart` |
| **Data processing** | `pandas`, `numpy`, `pandas-ta` |
| **Machine Learning** | `xgboost`, `scikit-learn`, `imbalanced-learn`, `joblib` |
| **Database** | MongoDB (`pymongo`) |
| **Visualization** | `matplotlib`, `plotly`, `chart.html` |

---

## 📦 Detailed Setup

### 1. Clone and enter the project

```bash
git clone https://github.com/vinzboiz/BOT-SUGGEST-TRADING.git
cd "BOT TRADING"
```

### 2. Create virtualenv & install dependencies

```bash
cd BotTrading
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Linux/macOS

pip install -r requirements.txt
```

### 3. Start MongoDB

- Install and run **MongoDB Community** on your machine (default URI `mongodb://localhost:27017/`).  
- Default database: `stock_trading` with collections such as `users` and `signals`.

### 4. Configure email & environment variables

Create a `.env` file inside `BotTrading/` (see [Environment Variables](#-environment-variables)) to configure:

- Gmail account for OTP & signal emails.
- MongoDB connection string (if you don’t use the default).

### 5. Prepare data & model

```bash
# Update stock data (CSVs in BotTrading/data/)
python fetch_stock_data.py

# Train or retrain the AI model
python train_model.py

# Generate predictions for one symbol (for example ACB)
python -c "from predict_by_model import run_prediction; run_prediction('ACB')"
```

### 6. Run the desktop app

```bash
python main.py
```

---

## 🔐 Environment Variables

Create a `.env` file inside `BotTrading/` (do **not** commit it) with variables such as:

| Variable | Required | Description |
|----------|----------|-------------|
| `MONGO_URI` | No (default `mongodb://localhost:27017/`) | MongoDB connection string |
| `EMAIL_SENDER` | Yes | Gmail address used to send OTP & signals |
| `EMAIL_APP_PASSWORD` | Yes | Gmail App Password (16‑character code) |
| `DEFAULT_STOCK_SOURCE` | No (default `TCBS`) | Data source used by `vnstock` |
| `DEFAULT_START_DATE` | No (default `2020-01-01`) | Start date for historical data fetching |

Example:

```env
MONGO_URI=mongodb://localhost:27017/
EMAIL_SENDER=youremail@gmail.com
EMAIL_APP_PASSWORD=your_app_password_here
DEFAULT_STOCK_SOURCE=TCBS
DEFAULT_START_DATE=2020-01-01
```

---

## 📁 Project Structure

```text
ROOT/
├── BotTrading/                  # Main application source
│   ├── data/                    # Stock CSV files
│   ├── main.py                  # PyQt entry point
│   ├── train_model.py           # XGBoost training script
│   ├── predict_by_model.py      # run_prediction(symbol)
│   ├── fetch_stock_data.py      # Fetch & update data via vnstock
│   ├── signal_handler.py        # Email & BUY/SELL logic, MongoDB
│   ├── plot_candlestick.py      # Candlestick chart (SSIChartApp)
│   ├── auth_window.py           # Login / registration / OTP
│   ├── requirements.txt         # Python dependencies
│   └── ...                      # Other scripts & utilities
└── README.md                    # This repository overview
```

---

## 📜 Scripts

Run these from inside `BotTrading/`:

| Command | Description |
|---------|-------------|
| `python fetch_stock_data.py` | Fetch and update stock data into `data/`. |
| `python train_model.py` | Retrain the AI model and save model/scaler. |
| `python -c "from predict_by_model import run_prediction; run_prediction('ACB')"` | Generate predictions for symbol `ACB`. |
| `python main.py` | Launch the PyQt desktop application. |

---

## 🔧 Common Issues

| Symptom | How to fix |
|---------|------------|
| **Cannot connect to MongoDB** | Ensure MongoDB is running (`mongod`) and `MONGO_URI` is correct (`mongodb://localhost:27017/`). |
| **Missing libraries (ImportError)** | Activate the virtualenv and run `pip install -r requirements.txt`. |
| **Gmail errors / cannot send email** | Use a Gmail App Password instead of your normal password; enable 2‑step verification and verify `EMAIL_SENDER` and `EMAIL_APP_PASSWORD`. |
| **No data from vnstock** | Check `STOCK_SYMBOL`, `START_DATE`, `SOURCE` and your internet connection; try again or change source. |
| **Shape mismatch when predicting** | Make sure `train_model.py` and `predict_by_model.py` use the same feature set and `window_size`; retrain the model if you change features. |

---

## 🤝 Contributing

1. **Fork** this repository and clone it locally.  
2. Create a **feature branch**: `git checkout -b feature/your-feature-name`.  
3. Follow the [Detailed Setup](#-detailed-setup) section and ensure existing features still work.  
4. Commit with clear messages and push your branch.  
5. Open a **Pull Request** describing your changes and motivation.

---

## 📄 License & Contact

- **License:** choose any license you prefer (MIT, ISC, GPL, …) and add a `LICENSE` file if needed.  
- **Contact / Issues / Suggestions:** open an Issue on this repository after it is published.

---

*BotTrading — an AI‑powered signal assistant for Vietnamese stocks, built with Python, PyQt and MongoDB.*

# 📈 BotTrading – VN Stock Signal Assistant

This repository contains a **Python desktop application** for analysing Vietnamese stock data and generating **AI‑based BUY/SELL signals** with a PyQt GUI and MongoDB for storage.

- The main project code lives in the `BotTrading/` folder.
- Inside `BotTrading/` you will find:
  - `README.vi.md` (Vietnamese documentation, if you create/rename it as such)
  - `README.en.md` (English documentation, if you create/rename it as such)
  - All Python sources (`main.py`, `train_model.py`, `predict_by_model.py`, `fetch_stock_data.py`, `signal_handler.py`, etc.).

## 🚀 Quick start (short)

```bash
cd BotTrading
python -m venv venv
venv\Scripts\activate   # on Windows
pip install -r requirements.txt

# Start the desktop app
python main.py
```

For full installation steps, features and architecture details, please see the README files inside the `BotTrading/` directory.

