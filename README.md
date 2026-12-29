# Crypto Statistical Arbitrage Research

Do simple momentum, mean-reversion and pairs signals make money in liquid crypto after trading costs? This project tests 19 signals and 190 coin pairs on daily data for 20 coins, then checks the results walk-forward and on held-out data.

**Short answer: no.** The strategies look reasonable on the data used to design them, but lose money when the same choices are made without hindsight.

| Net Sharpe ratio | In-sample | Walk-forward | Held-out: year before | Held-out: 201 days after |
|---|---|---|---|---|
| Momentum portfolio | 0.69 | -0.39 | 0.51 | -3.06 |
| Cointegrated pairs | 0.77 | -0.28 | not tested | not tested |

## Findings

- **Information coefficient (IC) and profit disagree.** Momentum signals have a rank IC near or below zero but positive returns before costs. Mean reversion is the other way round. A few very large rallies drive momentum's profit, and a rank-based IC barely sees them. Capping the top 1% of daily moves removes most of it.
- **The best signal is no better than luck.** It has a net Sharpe of 0.89, while the best of 19 signals with no skill would typically show about 1.0.
- **Cointegration is no more common than chance.** 8 of 190 pairs pass a 5% test, against 9.5 expected if none were cointegrated.
- **The later held-out period is the clearest result.** The fixed momentum portfolio lost money in the 201 days after the research sample, with a 95% interval for its Sharpe of -5.6 to -0.8.

## Notebooks

| Notebook | Contents |
|---|---|
| [crypto_stat_arb_research.ipynb](crypto_stat_arb_research.ipynb) | Main study: IC, ICIR and decay, signal leaderboard, portfolio construction, walk-forward tests, risk attribution, pairs trading, held-out data |
| [crypto_momentum_baseline.ipynb](crypto_momentum_baseline.ipynb) | Simple starting point: long-short momentum on BTC, ETH and SOL across six lookbacks |

## How the tests avoid common mistakes

- Every signal is recomputed on shortened data to confirm that it never uses future prices.
- Profit is dated on the day it is earned. A BTC-only portfolio is used to confirm that dates line up.
- Costs of 10 bps per dollar traded cover both legs of each pair and daily rebalancing.
- Significance tests allow for the number of signals and pairs tried.

The main notebook ends with the limitations and next steps.

## Running it

```bash
pip install -r requirements.txt
jupyter notebook
```

Needs Python 3.11 or newer. The first run downloads prices from Yahoo Finance into `data/`. After that, the main notebook takes under a minute.

Research only, not investment advice.
