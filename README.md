# OPTION-HEDGING-MODEL
### Volatility Arbitrage Fund Engine | Regime-Conditional Delta Hedging on NVDA

---

## Overview

A quantitative volatility arbitrage system that combines **Hidden Markov Model (HMM) regime detection**, **GARCH(1,1) + HAR-RV volatility forecasting**, and **Kelly-sized straddle positions** to exploit the spread between realized and implied volatility.

The system dynamically adjusts hedging aggressiveness, position sizing, and gamma exposure based on the prevailing market regime — simulating how a systematic vol-arb desk would operate.

---

## Strategy Thesis

Options are systematically mispriced relative to realized volatility. By:
1. Forecasting realized volatility more accurately than the market's implied vol
2. Detecting which market regime we're in (trending, ranging, crashing, vol-expansion)
3. Sizing positions via a fractional Kelly criterion
4. Delta-hedging residual directional exposure daily

...we can isolate and capture the **volatility risk premium** while remaining approximately market-neutral.

---

## Architecture

```
Raw Price Data (NVDA, 3Y)
        │
        ▼
┌─────────────────────────────────┐
│   INTELLIGENCE LAYER            │
│  ├── HMM Regime Detection       │  4 states: Range / Trend / Vol_Expansion / Crash
│  ├── GARCH(1,1) Vol Forecast    │  1-step ahead conditional volatility
│  ├── HAR-RV Forecast            │  1d / 1w / 1m realized vol blend
│  └── Vol Blend + VRP Z-Score    │  50/50 GARCH + HAR, normalized spread
└─────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────┐
│   META-CONTROLLER               │
│  Gamma Regime Signal:           │
│  ├── STRONG_LONG_GAMMA  (Crash) │
│  ├── LONG_GAMMA    (Vol_Exp+)   │
│  ├── SHORT_GAMMA   (Range-)     │
│  └── DIRECTIONAL_GAMMA (Trend)  │
└─────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────┐
│   EXECUTION ENGINE              │
│  ├── ATM Straddle (BS pricing)  │
│  ├── Kelly Position Sizing      │
│  ├── Min-Variance Hedge Ratio   │
│  ├── Gamma / Vega Hard Limits   │
│  ├── Vol Targeting (12% target) │
│  └── Drawdown Kill Switch       │
└─────────────────────────────────┘
```

---

## Key Components

### 1. HMM Regime Detection
A 4-state Gaussian HMM trained on `[log_return, realized_vol, vol_of_vol]` classifies each trading day into one of four market regimes. The regime governs hedge aggressiveness via a multiplier table:

| Regime | Hedge Multiplier | Gamma Posture |
|---|---|---|
| Range | 1.2x | SHORT_GAMMA |
| Trend | 0.6x | DIRECTIONAL |
| Vol_Expansion | 1.0x | LONG_GAMMA |
| Crash | 1.5x | STRONG_LONG_GAMMA |

### 2. Volatility Forecasting
- **GARCH(1,1)**: Captures volatility clustering and mean reversion
- **HAR-RV**: Heterogeneous Autoregressive model using 1-day, 1-week, 1-month realized vol
- **Blend**: 50/50 weighted combination for robustness
- **VRP Z-Score**: Normalized volatility risk premium signals position direction

### 3. Position Sizing (Kelly Criterion)
```
vol_edge = σ_forecast² - σ_implied²
kelly    = 0.25 × (vol_edge / vol_variance)    [clipped ±15%]
notional = capital × kelly
contracts = notional / (straddle_price × 100) × γ_weight × regime_scale
```
The `tanh(1.2 × VRP_Z)` gamma weight smoothly scales exposure from the VRP signal.

### 4. Min-Variance Delta Hedge
Rather than using raw Black-Scholes delta, the hedge ratio is computed from realized covariance:
```
h* = Cov(option_returns, stock_returns) / Var(stock_returns)
```
Updated daily using the prior 20-day rolling window.

### 5. Risk Management Stack
- **Gamma limit**: `max_gamma_risk = 0.0005 × capital`
- **Vega limit**: `max_vega_risk = 0.02 × capital`
- **Vol targeting**: Position scaled to maintain 12% annualized portfolio vol
- **Tail risk**: Contracts reduced by 70% in Crash regime
- **Kill switch**: Full liquidation if drawdown exceeds 25%

---

## Performance (Backtest: Mar 2024 – Jan 2026)

| Metric | Value |
|---|---|
| CAGR | 28.26% |
| Sharpe Ratio | 0.92 |
| Max Drawdown | -25.41% |
| Final Capital | $1,589,386 |
| Starting Capital | $1,000,000 |

> **Note**: Results use an implied volatility proxy (`realized_vol × 1.15`) in the absence of live options chain data. Backtested on NVDA. Past performance is not indicative of future results.

---

## Greeks Tracked

The system monitors and logs all four primary Greeks daily:

- **Delta** — hedged via stock position; target net delta ≈ 0
- **Gamma** — primary source of P&L from realized vol > implied vol
- **Vega** — exposure to changes in implied volatility level
- **Theta** — daily time decay cost of holding the straddle

---

## Tech Stack

| Component | Library |
|---|---|
| Data | `yfinance` |
| Regime Detection | `hmmlearn` (GaussianHMM) |
| Vol Forecasting | `arch` (GARCH), custom HAR-RV |
| Options Pricing | `scipy.stats.norm` (Black-Scholes) |
| Data Processing | `numpy`, `pandas` |
| Visualization | `matplotlib` |

---

## Limitations & Future Work

- **IV Proxy**: Currently approximates implied vol as `realized_vol × 1.15`. Replacing this with actual NSE/CBOE options chain data would make the VRP signal empirically grounded and significantly improve realism.
- **Walk-Forward Validation**: HMM and GARCH are currently fit in-sample. Adding rolling re-estimation with out-of-sample testing would quantify overfitting risk.
- **Transaction Costs**: Bid-ask spread and slippage are not modeled. A 7-day ATM straddle rolled daily would incur meaningful costs in practice.
- **Single Asset**: Extending to a basket of high-vol equities or index options (NIFTY/SPX) would diversify idiosyncratic risk.

---

## Author

**Jenil Paghdar**  
B.Tech (CSE) + MBA | Nirma University, Ahmedabad  
Interests: Quantitative Finance, Volatility Modeling, Algorithmic Trading  

[LinkedIn](https://linkedin.com/in/jenil-paghdar-ab6b12321) · [GitHub](https://github.com/WoLfy15) · jenilpaghdar@gmail.com

---

*Built as part of research into systematic volatility arbitrage strategies. Submitted to the Introduction to Options Trading Hackathon hosted by IIT Guwahati (2nd Place).*
