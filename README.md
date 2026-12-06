# TELLIN - Crypto Quantitative, Geopolitical & Analytical Terminal

- **Live site:** [https://tellin.vercel.app](https://tellin.vercel.app)
- **Repository:** [https://github.com/LaSserafim/tellin](https://github.com/LaSserafim/tellin)
- **Stack:** Python 3.9+, FastAPI, DeepSeek V3, TradingView, Chart.js

> **TELLIN** is a cryptocurrency quantitative terminal and geopolitical news analyzer. It combines live exchange screener data, news feeds, four drawdown tiers, a historical event ledger, and DeepSeek V3 research memos in a high-contrast black-and-green interface.

---

## 1. Overview & Modules

Cryptocurrency markets run 24/7, exhibit fat-tailed return distributions (excess kurtosis $K > 20$), and react sharply to **macro liquidity, geopolitical events, regulation, and major market participants**.

TELLIN organizes analysis into five modules:

| Module | Route / Tab | Analytical Focus | Core Outputs |
|---|---|---|---|
| **01. TradingView & Screener** | `CHARTS & SCREENER` | Technical charting & multi-coin liquidity screener | Live TradingView candlestick widget, dockable chart windows, symbol validator, 12-asset liquidity table |
| **02. News Sentiment & Geopolitics** | `SENTIMENT & GEOPOLITICS` | News scraping & scenario analysis | Google News & CoinTelegraph scraper, Geopolitical/Regulatory tags, DeepSeek V3 thesis, Bull/Bear arguments with sources, Verdict |
| **03. Stats & 4-Tier Drawdown** | `STATS & DRAWDOWNS` | Multi-timeframe performance, drawdown history & event ledger | 1h to Cycle returns, 4 Crypto Drawdown Tiers (-10%, -20%, -35%, -55%+), recovery times, underwater curve, 12-event Historical Ledger |
| **04. Deep AI Psychology Memo** | `AI PSYCHOLOGY MEMO` | Full-page research memo | Fear & Greed Index context, cycle stage, retail vs. large-holder positioning, scenario ranges, allocation notes |
| **05. Insider, Whale & Speculation** | `WHALES & SPECULATION` | Corporate treasuries & on-chain flow | CoinGecko public corporate treasuries, Spot ETF & MSTR proxies, DexScreener on-chain buy/sell flow, divergence check |

---

## 2. Core Methods

### 2.1 TradingView Symbol Validation & Exchange Resolver
Before loading a chart widget, TELLIN queries TradingView's symbol search endpoint (`symbol-search.tradingview.com/symbol_search/v3/`).
* If found: It picks the top liquid exchange pairing (`BINANCE:BTCUSDT`, `COINBASE:BTCUSD`, etc.) and loads the chart.
* If not found: It shows a clear inline notice (`SYMBOL DOES NOT EXIST ON TRADINGVIEW`) instead of a broken iframe.

### 2.2 The 4 Crypto Drawdown Tiers
Calibrated for 24/7 crypto volatility:
1. **Tier 1: Pullback (-10% to -20%)**: Normal leverage unwinding and profit-taking. Benchmark: 4-6x per year.
2. **Tier 2: Leverage Flush (-20% to -35%)**: Perpetual futures liquidations and funding resets. Benchmark: 2-3x per year.
3. **Tier 3: Bear Market Leg (-35% to -55%)**: Macro tightening, regulatory actions, and net outflows. Benchmark: Every 1-2 years.
4. **Tier 4: Capitulation / Crypto Winter (-55% to -85%+)**: Major shocks, insolvencies, and multi-year cycle bottoms. Benchmark: Every 3-4 years (halving cycle).

### 2.3 Historical Person & Event Movement Ledger
Major market inflection points mapped with context:
* **Donald Trump** (July 2024: US Strategic National Bitcoin Reserve keynote).
* **German BKA & Mt. Gox Trustee** (July 2024: 50,000 BTC government sale and creditor distribution).
* **Gary Gensler & US SEC** (Jan 2024: Spot Bitcoin ETF approval; June 2023: Binance/Coinbase suits).
* **Changpeng Zhao (CZ) & DOJ** (Nov 2023: $4.3B plea deal resolving regulatory overhang).
* **Sam Bankman-Fried (SBF) & FTX** (Nov 2022: Alameda insolvency and $15.5k cycle bottom).
* **Do Kwon & Luna Foundation Guard** (May 2022: $40B UST de-peg & 80,000 BTC reserve sale).
* **Jerome Powell & Federal Reserve** (March 2020: Emergency COVID QE; Nov 2021: rate hiking cycle).
* **China State Council** (May 2021: Ban on Bitcoin mining and crypto transactions).
* **Elon Musk & Tesla** (Feb 2021: $1.5B BTC treasury purchase; May 2021: suspension of BTC payments).
* **Michael Saylor & MicroStrategy** (Aug 2020: Corporate Bitcoin treasury adoption).

---

## 3. UI Design Notes

* **Layout**: Zero border-radius flat panel layout (`border-radius: 0`).
* **Colors**: Black (`#000000`), dark green panels (`#003822`), green (`#00f59b`), red (`#ff3b5c`), cyan (`#38bdf8`), amber (`#fbbf24`).
* **Typography**: `Plus Jakarta Sans` for UI headings and `JetBrains Mono` for data tables and figures.
* **Icons & Focus**: Inline SVG icons without decorative emojis, visible `:focus-visible` outlines, and keyboard navigation.

---

## 4. REST API Specification

| Endpoint | Method | Description |
|---|---|---|
| `GET /` | `GET` | Serves the single-page HTML terminal. |
| `GET /api/health` | `GET` | Service status, active models, and data feed check. |
| `GET /api/tv-validate?symbol=BTC` | `GET` | Checks whether a symbol exists on TradingView and returns the top exchange ticker. |
| `GET /api/screener` | `GET` | Prices, 24h changes, and market caps for tracked assets. |
| `GET /api/coin/{symbol}` | `GET` | DEX metrics, multi-timeframe performance, ATH, and drawdown from ATH. |
| `GET /api/fng` | `GET` | Alternative.me Fear & Greed Index score and 30-day history. |
| `GET /api/news/{symbol}` | `GET` | Google News & CoinTelegraph articles grouped by topic. |
| `GET /api/hypothesis/{symbol}` | `GET / POST` | DeepSeek V3 thesis, Bull/Bear arguments, and summary verdict. |
| `GET /api/drawdowns/{symbol}` | `GET` | 4-tier drawdown analysis, recovery times, and historical event ledger. |
| `GET /api/deep-memo/{symbol}` | `GET / POST` | Full-page research memo summarizing all modules. |
| `GET /api/insider-whales/{symbol}` | `GET` | Corporate treasuries, Spot ETF & MSTR proxies, on-chain order flow, and divergence view. |
| `POST /api/settings/key` | `POST` | Updates the DeepSeek API key at runtime. |

---

## 5. Quick Start

### Prerequisites
* Python 3.9 or higher
* Internet connection (for live data feeds and TradingView widget)

### 1. Launch Terminal Server
```bash
git clone https://github.com/LaSserafim/tellin.git
cd tellin
./run.sh
```
Or run directly via Python:
```bash
python3 backend/main.py
```

### 2. Open the Web App
Open your browser at:
```
http://127.0.0.1:3001
```

---

## 6. License
MIT License. Built for cryptocurrency market research and analysis.
