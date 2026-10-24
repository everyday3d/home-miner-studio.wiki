# 📊 Multi-Coin Live Yield Matrix

ASIC hardware designed for Bitcoin calculates hashes using the **SHA-256** cryptographic algorithm. Because numerous other cryptocurrencies also use SHA-256 (or merge-mine alongside it), your hardware can frequently earn higher net profits by targeting alternative coins or utilizing auto-exchange pools like Mining-Dutch.

Home Miner Studio's **Multi-Coin Live Yield Matrix** provides an automated real-time profitability leaderboard comparing all major SHA-256 coins.

---

## 🏆 Real-Time Profitability Leaderboard

The Yield Matrix dynamically ranks supported coins based on net profitability:

| Rank | Coin & Ticker | Algorithm | Block Subsidy | Network Difficulty | Estimated Daily Yield | Gross USD / Day | Net Profit / Day |
|:---:|:---|:---|:---:|:---:|:---:|:---:|:---:|
| 🥇 | **Wojak Coin** (`WOJAK`) | SHA-256 | `100,000 WJK` | Dynamic | ~45,000 WJK | ~$1.85 / day | **+$0.72 / day** |
| 🥈 | **Bitcoin Cash** (`BCH`) | SHA-256 | `3.125 BCH` | ~580.4 G | ~0.0028 BCH | ~$1.42 / day | **+$0.29 / day** |
| 🥉 | **Bitcoin** (`BTC`) | SHA-256 | `3.125 BTC` | ~92.5 T | ~0.000018 BTC | ~$1.26 / day | **+$0.13 / day** |
| 4 | **DigiByte** (`DGB`) | SHA-256 | `645 DGB` | ~1.4 M | ~85 DGB | ~$0.98 / day | **-$0.15 / day** |
| 5 | **Bellcoin** (`BELLS`) | SHA-256 / AuxPoW | `50 BELLS` | ~340 K | ~0.85 BELLS | ~$0.72 / day | **-$0.41 / day** |

---

## 🧮 Mathematical Revenue & Cost Formulas

Home Miner Studio's backend calculation engine (`coordinator.py` & `market.py`) computes net yields dynamically:

### 1. Estimated Daily Coin Production
$$\text{Daily Coins} = \frac{\text{Fleet Hashrate (H/s)} \times 86,400}{\text{Network Difficulty} \times 2^{32}} \times \text{Block Reward}$$

### 2. Gross 24-Hour Revenue (USD)
$$\text{Gross Daily USD} = \text{Daily Coins} \times \text{Live Spot Price (USD)}$$

### 3. Daily Electricity Power Cost (USD)
$$\text{Daily Power Cost} = \left(\frac{\text{Total Fleet Watts}}{1,000} \times 24\right) \times \text{Electricity Tariff (\$/kWh)}$$

### 4. Net 24-Hour Profit & Monthly Projections
$$\text{Net 24h Profit} = \text{Gross Daily USD} - \text{Daily Power Cost}$$
$$\text{Monthly Projected Profit} = \text{Net 24h Profit} \times 30.5$$

---

## 📈 Market Telemetry & Multi-Timeframe Charts

Home Miner Studio includes an integrated price engine that polls **CoinGecko** and **Kraken** with a resilient 15-minute cache TTL:

- **Spot Prices**: Live USD spot price with 24-hour percentage change.
- **Interactive Timeseries**: Downsampled historical price points across 4 timeframes:
  - **`24H`**: 24 hourly points.
  - **`7D`**: 14 points over the past week.
  - **`30D`**: 30 daily price points.
  - **`1Y`**: 52 weekly price points over the past 365 days.
- **High / Low Stats**: Automatic calculation of timeframe High, Low, and Net Percentage Gain/Loss.

---

## 🔄 1-Click "Switch Pool" Row Action

Each row in the Yield Matrix includes an active status indicator and a **Switch Pool** button:
- If a miner in your fleet is currently mining that coin, an emerald badge (`● Active`) is displayed.
- Clicking **Switch Pool** immediately pre-populates the 1-Click Stratum Switcher modal with the recommended stratum host and port for that coin!
