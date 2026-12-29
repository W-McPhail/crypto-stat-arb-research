# Crypto Statistical Arbitrage Research

Signal research on 20 liquid crypto assets using two years of daily bars, with an emphasis on out-of-sample validation.

## Notebooks

| Notebook | Contents |
|---|---|
| [crypto_stat_arb_research.ipynb](crypto_stat_arb_research.ipynb) | Main study: 20 momentum and mean-reversion signals, Spearman IC / ICIR and IC decay, net-of-cost backtests, walk-forward validation, portfolio construction, BTC factor attribution, and cointegration pairs trading |
| [crypto_momentum_baseline.ipynb](crypto_momentum_baseline.ipynb) | Earlier baseline: cross-sectional momentum on BTC, ETH and SOL across lookback windows |

## Findings

- **Momentum:** the rank-normalized portfolio has an in-sample Sharpe of 0.35 after costs, but -0.85 in walk-forward testing.
- **Mean reversion:** small positive IC at short horizons, but turnover is high and every variant loses money after 10 bps costs.
- **Pairs:** 8 of 190 pairs pass a 5% cointegration test, about what chance would produce. Walk-forward Sharpe is 0.23, indistinguishable from zero over one year.

None of these strategies is tradeable as tested.

## Running it

```bash
pip install -r requirements.txt
jupyter notebook
```

Prices come from Yahoo Finance. The main study uses a fixed window (10 June 2024 to 9 June 2026); the baseline notebook uses the two years up to the day you run it.

Research only, not investment advice.
