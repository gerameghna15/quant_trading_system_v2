# NIFTY Quantitative Trading System  
**EMA + Regime Detection + ML Confidence Filtering**

---

## 📌 Project Overview
This project implements an end-to-end quantitative trading analysis pipeline on NIFTY 5-minute data.  
The system integrates technical indicators, options-derived features, regime detection, and machine learning models to study strategy behavior, robustness, and risk characteristics.

The emphasis of this project is on **interpretability, disciplined evaluation, and statistical honesty**, rather than overfitted prediction or live trading deployment.

---

## 🧠 Objectives
- Build a clean, aligned multi-source data pipeline  
- Engineer meaningful technical and options-based features  
- Detect market regimes using statistical models  
- Design and backtest a rule-based trading strategy  
- Explore ML models as confidence scorers  
- Analyze trade performance and risk behavior  

---

## 📂 Project Structure
quant_trading/
├── data/
│   ├── nifty_spot_5min.csv
│   ├── nifty_spot_5min_clean.csv
│   ├── nifty_spot_daily_clean.csv
│   ├── nifty_spot_daily_yahoo.csv
│   │
│   ├── nifty_futures_5min.csv
│   ├── nifty_futures_5min_clean.csv
│   │
│   ├── nifty_options_5min.csv
│   ├── nifty_options_5min_clean.csv
│   │
│   ├── nifty_merged_5min.csv
│   ├── nifty_merged_5min_with_ema.csv
│   ├── nifty_merged_5min_with_features.csv
│   ├── nifty_merged_5min_with_greeks.csv
│   │
│   ├── nifty_features_5min.csv
│   ├── nifty_features_5min_with_regime.csv
│   │
│   ├── nifty_strategy_with_positions.csv
│   ├── nifty_strategy_signals.csv
│   ├── nifty_trades.csv
│   └── ml_trade_dataset.csv
│
├── notebooks/
│   ├── 01_data_acquisition.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_feature_engineering.ipynb
│   ├── 04_regime_detection.ipynb
│   ├── 05_baseline_strategy.ipynb
│   ├── 06_ml_models.ipynb
│   └── outlier_analysis.ipynb
│   └── insights.ipynb
│
├── plots/
│   ├── price_with_regime_overlay.png
│   ├── regime_duration_histogram.png
│   └── transition_matrix_heatmap.png
│
├── results/
│   ├── backtest_metrics_train.csv
│   ├── backtest_metrics_test.csv
│   ├── backtest_report.txt
│   ├── equity_curve_train.csv
│   ├── equity_curve_test.csv
│   ├── xgb_cv_results.csv
│   ├── xgb_feature_importance.csv
│   ├── xgb_confidence_weighted_results.csv
│   ├── lstm_confidence_weighted_results.csv
│   ├── insights_summary.txt
│   └── data_cleaning_report.txt
│
├── models/
│   ├── xgb_model.json
│   └── lstm_model.keras
│
├── requirements.txt
└── README.md


---

## ⚙️ Methodology

### 1. Data Acquisition & Cleaning
- Spot, futures, and options data sampled at 5-minute frequency  
- Strict timestamp alignment across instruments  
- One-row-per-candle enforcement  
- Removal of missing and inconsistent data  

### 2. Feature Engineering
- EMA indicators (EMA-5, EMA-15)  
- Spot and futures returns  
- Options-derived features:
  - Implied volatility  
  - Put–Call Ratio (OI and volume)  
  - Greeks (delta, gamma, vega)  
- Futures basis and time-based features  

### 3. Market Regime Detection
- Hidden Markov Model (HMM) used for regime identification  
- Regimes broadly interpreted as bullish, neutral, and bearish  
- Regime labels used as filters in strategy logic  

### 4. Baseline Trading Strategy
- EMA crossover logic  
- Regime-based trade filtering  
- Long and short positions  
- Candle-level backtesting  
- Trades explicitly stored for analysis  

### 5. Machine Learning Models (Exploratory)
Two ML models are trained in an exploratory manner:

- XGBoost  
- LSTM (sequence-based neural network)  

Targets:
- Short-horizon future price direction (next 3 candles)

Important:
ML outputs are treated as **confidence scores**, not direct trading signals.

Saved models:
models/xgb_model.json
models/lstm_model.keras


### 6. ML-Enhanced Backtesting
- Baseline strategy compared with ML-filtered variants  
- Trades taken only when ML confidence exceeds 0.5  
- Performance compared conservatively  

### 7. High-Performance Trade Analysis
- Profitable trades analyzed using 3-sigma Z-score  
- No extreme profit outliers detected  
- Indicates stable, evenly distributed profitability  

Insights are automatically generated and saved to:
results/insights_summary.txt


---

## 📊 Key Findings
- Strategy performance is not driven by rare extreme trades  
- ML confidence filters did not outperform the baseline strategy  
- EMA + regime logic provides stable and interpretable behavior  
- ML models add limited incremental value at short horizons  

---

## ▶️ How to Run

1. Install dependencies:
```bash
python3.10 -m pip install -r requirements.txt

Run notebooks sequentially:

01 → 07


Outputs are generated in:

data/

plots/

results/

models/

⚠️ Notes

Recommended Python version: 3.10

Analysis is offline and research-focused

No live trading or real-time execution

Results are reported without performance inflation

👤 Author: Meghna Gera

Quantitative Trading Project
Focused on robustness, interpretability, and disciplined analysis.