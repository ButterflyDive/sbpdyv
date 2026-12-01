> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# AlphaMaster

A quantitative factor-mining hub built on deep neural network reinforcement learning: it automatically searches for interpretable factor formulas from Parquet / MT5 candlestick data, with web-based training, backtesting, and real-time signal analysis.

**QQ group: 1140687815**

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](LICENSE)

![Web console overview](docs/images/00_hero.png)

Repo: [github.com/rosemarycox5334-debug/AlphaMaster](https://github.com/rosemarycox5334-debug/AlphaMaster)

---

## What it does

AlphaMaster turns "factor mining" into an actionable pipeline:

1. **Training**: uses reinforcement learning to search for formulas across a feature + operator space, selecting the best by validation performance
2. **Backtesting**: simulates trading on historical data with continuous positions via `tanh(factor)`, showing the equity curve and performance
3. **Real-time analysis**: recomputes signals after each period's close, showing direction and confidence; direction reversals can trigger Feishu (Lark) alerts

Formulas are stored as token sequences (e.g. `strategies/best_BTCUSDT.json`) and executed by the StackVM interpreter. Training, backtesting, and real-time analysis all share the same signal logic.

---

## Web console (recommended entry point)

```bash
pip install -r requirements.txt
python run_web.py --port 8765
```

Open [http://127.0.0.1:8765](http://127.0.0.1:8765) in your browser. The UI has three steps:

| Step | What it does |
|------|--------------|
| **01 Model training** | Pick a Parquet file, start / retrain, view curves and logs, export strategies and checkpoints |
| **02 Strategy backtest** | Pick a strategy JSON, set fees / slippage, view performance and the equity curve |
| **03 Real-time analysis** | Monitor multiple data sources, update signals after close; optional Feishu reversal alerts |

### Model training

![Training page](docs/images/01_train.png)

- Parquet naming: `{symbol}_{timeframe}.parquet`, e.g. `BTCUSDT_H1.parquet`, `XAUUSD_H1.parquet`
- **Start training**: resumes from a checkpoint if one exists
- **Retrain**: clears the checkpoint and searches from scratch; an existing better strategy acts as a score floor, so weaker results won't overwrite it
- Shows best score, validation score, training curves, and the best formula; optional AI analysis of the current training run

### Strategy backtest

![Backtest page](docs/images/02_backtest.png)

- Position: `position = tanh(factor)` — stronger signals mean larger positions
- Costs: commission + slippage (defaults around 0.02% / 0.01%)
- Output: total return, Sharpe, Sortino, profit/loss ratio, rolling Sharpe, and the equity curve

![Example equity curve](docs/images/04_equity.png)

### Real-time analysis

![Real-time analysis page](docs/images/03_realtime.png)

- Data sources: MT5 / OKX and others (depending on what's available in the UI)
- **Signals are only recomputed after the current timeframe's candle closes**; unclosed bars don't contribute
- Cards show direction (bullish / bearish / uncertain) and confidence level
- Optional Feish

---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
