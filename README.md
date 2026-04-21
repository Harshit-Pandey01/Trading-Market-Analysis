# Bitcoin Trader Performance vs Market Sentiment Analysis

> **Assignment:** Explore the relationship between trader performance and market sentiment using Hyperliquid historical data and the Bitcoin Fear & Greed Index.

---

## Datasets

| File | Description | Rows |
|------|-------------|------|
| `historical_data.csv` | Hyperliquid on-chain trade executions (2024) | 211,224 |
| `fear_greed_index.csv` | Daily Bitcoin Fear & Greed Index with classification | 2,644 |

---

## Project Structure

```
Primetrade-AI-Assignment/
│
├── main.ipynb                  # Full analysis notebook
├── README.md                   # This file
├── historical_data.csv         # Hyperliquid trader data
├── fear_greed_index.csv        # Fear & Greed Index
│
└── charts/                     # Auto-generated on notebook run
    ├── 01_pnl_distribution.png
    ├── 02_trade_count_volume.png
    ├── 03_sentiment_performance.png
    ├── 04_long_short_analysis.png
    ├── 05_monthly_pnl_fg.png
    ├── 06_sharpe_by_sentiment.png
    ├── 07_top_traders.png
    ├── 08_top5_heatmap.png
    ├── 09_daily_pnl_scatter.png
    └── 10_coins_fees.png
```

---

## Setup & Run

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/Primetrade-AI-Assignment.git
cd Primetrade-AI-Assignment

# 2. Create and activate virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install pandas numpy matplotlib seaborn notebook

# 4. Launch the notebook
jupyter notebook main.ipynb
```

Run all cells top to bottom (`Kernel → Restart & Run All`).

---

## Analysis Sections

| # | Section | Description |
|---|---------|-------------|
| 1 | Data Loading & Inspection | Schema, dtypes, null checks |
| 2 | Cleaning & Preprocessing | Date parsing, merge on date key |
| 3 | EDA | PnL distribution, cumulative curve, volume by sentiment |
| 4 | Sentiment vs Performance | Mean PnL, win rate per sentiment |
| 5 | Long vs Short Behaviour | Direction breakdown, L/S ratio by regime |
| 6 | Monthly PnL Trend | PnL vs avg F&G score over time (dual axis) |
| 7 | Risk-Adjusted Returns | Daily Sharpe proxy by sentiment |
| 8 | Top Trader Profiling | Account-level stats, win rate heatmap |
| 9 | Worst Loss Days | Daily PnL extremes tagged by sentiment |
| 10 | Asset & Fee Analysis | Coin concentration, fees as % of PnL |
| 11 | Key Insights | Actionable conclusions + strategy table |
| 12 | Final Summary | Aggregate stats printout |

---

## Key Findings

### 1 — Extreme Greed = highest raw PnL, worst risk-adjusted return
Extreme Greed delivers the highest mean PnL per trade (**$130**) but the lowest daily Sharpe proxy (**0.337**). Neutral sentiment is the most *consistent* regime (Sharpe **0.576**) — best for risk-managed trading.

### 2 — Shorts strongly outperform longs during Fear
During Fear, short trades averaged **$207.88** vs **$83.00** for longs — a **2.5× edge**. The same advantage holds in Extreme Fear. This is the sharpest actionable edge in the dataset.

### 3 — Traders are systematically biased against the optimal direction
Despite shorts being more profitable in Fear, traders opened **2× more longs than shorts** (L/S ratio = 2.0 in Extreme Fear). A clear behavioural bias that consistently works against profitability.

### 4 — Elite concentration: 3 traders = 44% of all PnL
29 of 32 accounts are profitable. The top 3 accounts generated **$4.68M** combined out of $10.25M total. The #2 account holds a **98.9% win rate** across all sentiment regimes — consistent with algorithmic execution.

### 5 — Worst loss days cluster on Greed
6 of the 10 worst loss days occurred during Greed or Extreme Greed (FGI ≥ 70). The single worst day was **−$419K** (FGI = 72). Traders over-extend in confident markets, then get caught in reversals.

### 6 — HYPE token dominates volume
HYPE accounts for **31% of all closed trades** — more than BTC + ETH + SOL combined. Significant single-asset concentration risk.

---

## Strategy Recommendations

| Sentiment | Best Direction | Notes |
|-----------|---------------|-------|
| Extreme Fear | **Short** | Longs are popular but underperform by 35% |
| Fear | **Short strongly** | 2.5× PnL vs longs — clearest edge |
| Neutral | Either | Highest Sharpe — most consistent regime |
| Greed | **Long** (size down) | Shorts popular but longs outperform |
| Extreme Greed | Long for raw returns | Reduce leverage — highest drawdown risk |

---

## Tech Stack

- Python 3.x
- pandas, numpy
- matplotlib, seaborn
- Jupyter Notebook
