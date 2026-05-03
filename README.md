# Rolling Z-Score Mean-Reversion Trading System

A complete, production-grade automated trading system implementing a rolling
Z-Score mean-reversion strategy on 15-minute NASDAQ bars in Python.

**Broker**: Interactive Brokers (UK-accessible, Python API, low-latency NASDAQ access)  
**Bars**: 15-minute OHLCV  
**Symbols**: QQQ, AAPL, MSFT, NVDA or any configurable NASDAQ equity / ETF

---

## Project Structure

```
zscore_trading/
├── config/
│   ├── config.yaml              ← Main strategy + broker settings
│   └── secrets.yaml.template   ← Copy to secrets.yaml, add credentials
├── data/
│   ├── historical.py            ← yfinance downloader + cache (backtest)
│   └── realtime.py              ← IBKR real-time 15-min bar feed (live)
├── strategy/
│   └── zscore.py                ← Z-score computation + signal engine
├── backtest/
│   └── engine.py                ← Event-driven backtester with costs
├── execution/
│   └── broker.py                ← IBKR order management + reconciliation
├── live/
│   └── trader.py                ← Live trading orchestration loop
├── utils/
│   ├── logging_config.py        ← loguru-based logging
│   └── metrics.py               ← PnL, Sharpe, drawdown, trade stats
├── main_backtest.py             ← Run backtest
├── main_live.py                 ← Run live trader
└── requirements.txt
```

---

## Strategy Logic

### Z-Score Calculation
```
source = close price  (not log returns)
mean_t = rolling mean of close over 70 bars
std_t  = rolling std  of close over 70 bars
z_t    = (close_t − mean_t) / std_t
```

A 15-min rolling window of 70 bars ≈ 17.5 hours of market time (~2.7 sessions).

### Signal Rules

| Event | Condition | Action |
|-------|-----------|--------|
| Long entry  | z crosses ABOVE −1.5 | Buy |
| Short entry | z crosses BELOW +1.5 | Sell short |
| Long exit   | z crosses ABOVE  0.0 | Close long |
| Short exit  | z crosses BELOW  0.0 | Close short |
| Long stop   | z crosses BELOW −3.0 | Stop out long |
| Short stop  | z crosses ABOVE +3.0 | Stop out short |

### Cost Model (Backtest)
- Commission: $0.005/share (IBKR tiered approximation)
- Slippage: 2 basis points per side (applied adversarially to fill price)
- Fills: at **next bar open** (no look-ahead bias)

---

## Setup

### 1. Python Environment

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Python 3.10+ required.

### 2. Configuration

Copy the secrets template:
```bash
cp config/secrets.yaml.template config/secrets.yaml
```

Edit `config/secrets.yaml` and add your IBKR account number:
```yaml
ibkr:
  account: "U1234567"
```

Adjust strategy parameters in `config/config.yaml` as needed.

---

## Running the Backtest

```bash
# Backtest all symbols in config (2018–2024)
python main_backtest.py

# Single symbol override
python main_backtest.py --symbol QQQ --start 2020-01-01 --end 2024-06-01

# Force re-download (ignore cache)
python main_backtest.py --symbol QQQ --no-cache
```

### Backtest Outputs

```
results/
  QQQ_trades.csv        ← Full trade list with PnL, costs, hold time
  QQQ_equity.csv        ← Bar-by-bar equity curve
  QQQ_chart.png         ← Equity / drawdown / Z-score plot
  (console)             ← Performance metrics table
```

**Sample metrics output:**
```
============================================================
  BACKTEST PERFORMANCE REPORT
============================================================
  Initial Capital               100000.0
  Final Capital                 142300.0
  Total Return Pct              42.3
  Annualised Return Pct         7.1
  Sharpe                        0.87
  Sortino                       1.23
  Max Drawdown Pct             -14.2
  Total Trades                  183
  Win Rate Pct                  57.4
  ...
```

---

## Interactive Brokers Setup (UK)

### Why IBKR?
Interactive Brokers is the best choice for UK retail traders needing NASDAQ access:
- UK entity: IBKR UK (FCA regulated) or IBKR Ireland (MiFID II)
- Direct NASDAQ market access with SmartRouting
- Python API: `ib_insync` wraps their native TWS API
- Competitive commissions (~$0.005/share tiered)
- Paper trading account available

### Account Setup

1. Open account at [interactivebrokers.co.uk](https://www.interactivebrokers.co.uk)
2. Apply for a **Margin Account** (required for short selling)
3. Request US options/equities permissions: Account Management → Trading Permissions
4. Request **US Options Level 1** at minimum; **US Stocks** (required)
5. For short selling: ensure margin permissions are granted

### API Setup

#### Option A — TWS (Trader Workstation)
1. Download TWS from [ibkr.com/tws](https://www.interactivebrokers.com/en/trading/tws.php)
2. Log in to TWS
3. Go to **File → Global Configuration → API → Settings**
4. Check: **"Enable ActiveX and Socket Clients"**
5. Set **Socket Port**: 7497 (paper) or 7496 (live)
6. Check: **"Allow connections from localhost only"** (security)
7. Uncheck: **"Read-Only API"**

#### Option B — IB Gateway (lighter weight, recommended for servers)
1. Download IB Gateway from the same page
2. Log in and configure API port: 4002 (paper) or 4001 (live)
3. Update `config/config.yaml`:
   ```yaml
   ibkr:
     port: 4002   # IB Gateway paper
   ```

### Market Data Subscription
For real-time quotes (required for live trading):
- Account Management → Market Data Subscriptions
- Subscribe to: **US Securities Snapshot and Futures Value Bundle**
  (includes NASDAQ top-of-book, ~$10–15/month, waived with >$30 commissions)
- Without subscription, API defaults to **delayed data (15-min lag)**; the code
  requests data type 3 (delayed) as fallback

---

## Running Live

### Step 1 — Extensive Paper Testing

```bash
# Start TWS paper trading session (port 7497)
python main_live.py        # runs on paper by default
```

Paper test for at least **1 full month** across varying market conditions before
going live with real capital.

### Step 2 — Live Trading

```bash
# Switch to live TWS session (port 7496) — REAL MONEY
python main_live.py --live
```

**Ctrl+C** triggers graceful shutdown: all positions are flattened before exit.

### Safety Features
- **Pre-close flatten**: All positions closed at 15:55 ET (5 min before close)
- **Reconciliation**: Hourly comparison of expected vs IBKR actual positions
- **Reconnection**: Automatic reconnect on connection loss (5 retries)
- **Emergency flatten**: Triggered on any unhandled exception
- **Rate limiting**: Built into ib_insync; order pace respected automatically
- **Error logging**: All IBKR error codes logged to file

---

## Market Hours Handling (UK perspective)

NASDAQ regular session:
- **Winter (GMT)**: 14:30 – 21:00 UTC
- **Summer (BST)**: 13:30 – 20:00 UTC

The system uses `pytz` (America/New_York timezone) for all time calculations —
no hardcoded UTC offsets. US and UK DST transitions happen on different dates,
so absolute UTC times shift. The code handles this correctly.

Bars outside 09:30–16:00 ET are ignored. The main loop sleeps when the market
is closed and wakes itself before the next open.

**Important**: IBKR's `useRTH=True` flag restricts historical bars and real-time
feeds to regular trading hours, preventing pre/post-market data from distorting
the rolling Z-score window.

---

## 15-Minute Bar Handling

- **Historical (backtest)**: yfinance `interval="15m"` — filtered to
  `between_time("09:30", "15:45")` to remove pre/post-market bars
- **Live (IBKR)**: `barSizeSetting="15 mins"`, `useRTH=True` — bars auto-align
  to the quarter-hour clock (09:30, 09:45, 10:00, …)
- **Rolling window**: computed on the last 70 completed bars (open bars are
  visible in the deque but signals only fire on bar-close callbacks)
- **No gaps on non-trading days**: weekends and US market holidays produce no
  bars; the window naturally spans more calendar days but the correct count of
  trading bars

---

## Modifying the Strategy

All strategy parameters are in `config/config.yaml`:

```yaml
strategy:
  rolling_window: 70    # Change lookback period
  entry_z: 1.5          # Tighten (e.g. 1.0) or widen (e.g. 2.0)
  exit_z: 0.0           # Mean-reversion target (0 = exit at mean)
  stop_z: 3.0           # Stop loss threshold
```

To switch to log returns (as in PineScript `useLog=true`), set:
```yaml
strategy:
  use_log_returns: true
```

---

## Disclaimer

This software is for educational and research purposes. Trading involves
substantial risk of loss. Past backtest performance does not guarantee future
results. Always consult a qualified financial adviser. The authors accept no
liability for financial losses arising from use of this system.

---

## Quick-Start Checklist

- [ ] Python 3.10+ installed
- [ ] `pip install -r requirements.txt` completed
- [ ] `config/secrets.yaml` created with IBKR account number
- [ ] IBKR account open with US equities permissions
- [ ] TWS or IB Gateway running with API enabled
- [ ] Market data subscription active (or delayed data accepted)
- [ ] Paper backtest run successfully
- [ ] Paper live test run for 1+ month
- [ ] Understand the strategy logic and risk before going live
