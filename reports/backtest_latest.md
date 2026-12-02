# Backtest report (2026-12-02)

Weights: `settings.yaml`. Universe: nasdaqtrader, price >= $2.0, 20-day $ volume >= $5,000,000. Cost 10 bps per pick.

## Current weights, full period

### 5-day hold

260 weekly periods, 2021-12-03 to 2026-11-20, 1300 picks, 5-day hold.

| Metric | Value |
|---|---|
| Hit rate (pick went up) | 51.8% |
| Beat the benchmark | 48.7% |
| Avg pick return | +0.40% |
| Median pick return | +0.17% |
| Avg excess vs benchmark | +0.18% |
| Avg excess vs universe | +0.10% |
| Mean rank IC | 0.005 (t = 0.5, positive 51.2% of weeks) |
| Top minus bottom quintile | -0.07% |
| Equal-weight picks, total return | +141.11% (benchmark +69.03%) |
| CAGR | +18.60% (benchmark +10.71%) |
| Sharpe | 0.80 (benchmark 0.72) |
| Max drawdown | -33.38% (benchmark -16.89%) |

| Slot | Picks | Hit rate | Avg excess |
|---|---|---|---|
| momentum | 1040 | 51.7% | +0.15% |
| sleeper | 260 | 51.9% | +0.29% |

### 10-day hold

259 weekly periods, 2021-12-03 to 2026-11-13, 1295 picks, 10-day hold.

| Metric | Value |
|---|---|
| Hit rate (pick went up) | 55.1% |
| Beat the benchmark | 51.3% |
| Avg pick return | +0.95% |
| Median pick return | +0.73% |
| Avg excess vs benchmark | +0.51% |
| Avg excess vs universe | +0.36% |
| Mean rank IC | 0.005 (t = 0.5, positive 53.7% of weeks) |
| Top minus bottom quintile | -0.07% |

| Slot | Picks | Hit rate | Avg excess |
|---|---|---|---|
| momentum | 1036 | 55.3% | +0.42% |
| sleeper | 259 | 54.1% | +0.86% |

### 21-day hold

257 weekly periods, 2021-12-03 to 2026-10-30, 1285 picks, 21-day hold.

| Metric | Value |
|---|---|
| Hit rate (pick went up) | 56.8% |
| Beat the benchmark | 50.7% |
| Avg pick return | +2.33% |
| Median pick return | +1.53% |
| Avg excess vs benchmark | +1.28% |
| Avg excess vs universe | +1.04% |
| Mean rank IC | 0.011 (t = 1.1, positive 54.5% of weeks) |
| Top minus bottom quintile | -0.02% |

| Slot | Picks | Hit rate | Avg excess |
|---|---|---|---|
| momentum | 1028 | 56.2% | +1.08% |
| sleeper | 257 | 59.1% | +2.07% |

## Walk-forward tuning (out of sample)

Each test window uses weights picked only from data before it.

### Tuned weights, out of sample

156 weekly periods, 2023-12-01 to 2026-11-20, 780 picks, 5-day hold.

| Metric | Value |
|---|---|
| Hit rate (pick went up) | 50.0% |
| Beat the benchmark | 46.7% |
| Avg pick return | +0.38% |
| Median pick return | +0.00% |
| Avg excess vs benchmark | +0.12% |
| Avg excess vs universe | +0.04% |
| Mean rank IC | 0.005 (t = 0.4, positive 51.9% of weeks) |
| Top minus bottom quintile | +0.06% |
| Equal-weight picks, total return | +53.46% (benchmark +43.68%) |
| CAGR | +14.84% (benchmark +12.42%) |
| Sharpe | 0.59 (benchmark 0.85) |
| Max drawdown | -41.67% (benchmark -16.89%) |

| Slot | Picks | Hit rate | Avg excess |
|---|---|---|---|
| momentum | 624 | 49.8% | +0.11% |
| sleeper | 156 | 50.6% | +0.20% |

### Default weights, same windows

156 weekly periods, 2023-12-01 to 2026-11-20, 780 picks, 5-day hold.

| Metric | Value |
|---|---|
| Hit rate (pick went up) | 54.9% |
| Beat the benchmark | 49.6% |
| Avg pick return | +0.73% |
| Median pick return | +0.39% |
| Avg excess vs benchmark | +0.47% |
| Avg excess vs universe | +0.39% |
| Mean rank IC | 0.012 (t = 0.9, positive 49.4% of weeks) |
| Top minus bottom quintile | +0.03% |
| Equal-weight picks, total return | +179.80% (benchmark +43.68%) |
| CAGR | +39.43% (benchmark +12.42%) |
| Sharpe | 1.42 (benchmark 0.85) |
| Max drawdown | -23.74% (benchmark -16.89%) |

| Slot | Picks | Hit rate | Avg excess |
|---|---|---|---|
| momentum | 624 | 55.0% | +0.46% |
| sleeper | 156 | 54.5% | +0.53% |

### Folds

| train_start | test_start | test_end | train_objective | test_ic_tuned | test_ic_default | test_excess_tuned | test_excess_default |
|---|---|---|---|---|---|---|---|
| 2021-12-03 | 2023-12-01 | 2024-05-24 | 0.5329 | 0.0059 | 0.0162 | 0.0082 | 0.0043 |
| 2022-06-03 | 2024-05-31 | 2024-11-22 | 0.8440 | -0.0087 | 0.0054 | -0.0119 | -0.0055 |
| 2022-12-02 | 2024-11-29 | 2025-05-23 | 0.8665 | 0.0153 | 0.0210 | -0.0067 | -0.0041 |
| 2023-06-02 | 2025-05-30 | 2025-11-21 | 0.8058 | 0.0078 | 0.0117 | -0.0017 | 0.0134 |
| 2023-12-01 | 2025-11-28 | 2026-05-22 | 1.1282 | 0.0123 | 0.0153 | 0.0191 | 0.0120 |
| 2024-05-31 | 2026-05-29 | 2026-11-20 | 1.3703 | -0.0040 | -0.0007 | 0.0092 | 0.0099 |

### New weights (average of fold winners)

| rs | mom_12_1 | prox_52w_high | accel | ud_volume | rel_volume | tightness | trend_template | rsi_sweet | breakout |
|---|---|---|---|---|---|---|---|---|---|
| 0.129 | 0.068 | 0.076 | 0.118 | 0.089 | 0.191 | 0.049 | 0.086 | 0.137 | 0.057 |

## Read this before trusting the numbers

- **Survivorship bias.** The universe is today's listed stocks. Companies that were delisted
  or went bankrupt during the test aren't in it, which flatters absolute returns. Rank IC
  and excess vs the universe are less affected than raw returns.
- **Social buzz isn't in the backtest.** Free sources have no history. Every live run saves
  a snapshot to `data/social_history/`; once there are enough weeks, social can be tested too.
- **Costs.** Each pick is charged the configured round-trip cost. Small caps can cost more.
- **The out-of-sample section is the honest one.** In-sample numbers use weights that may
  have been tuned on the same data.
