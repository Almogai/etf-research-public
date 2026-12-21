# Weekly learning — 2026-12-18

Which factors predicted returns vs QQQ over the following 5 and 20 trading days? **IC** = rank correlation between a factor and the later excess return (+0.05 is useful, 0 is nothing, negative is the wrong way). **Spread** = how much the top 20% of stocks on the factor beat the bottom 20% on average. **t** above 2 means the result was consistent.

## History: price factors, last 12 months (no look-ahead)

| Factor | Horizon | Samples | IC | t | IC > 0 | Top–bottom spread |
|---|---|---|---|---|---|---|
| trend | 5 days | 51 | -0.010 | -0.4 | 51% | -0.15% |
| momentum | 5 days | 51 | -0.004 | -0.2 | 47% | -0.02% |
| relative_strength | 5 days | 51 | -0.021 | -0.7 | 51% | -0.33% |
| volatility | 5 days | 51 | -0.017 | -0.9 | 39% | -0.32% |
| liquidity | 5 days | 51 | +0.003 | 0.1 | 53% | +0.15% |
| price score (combined) | 5 days | 51 | -0.012 | -0.5 | 49% | -0.15% |
| trend | 20 days | 13 | -0.029 | -0.5 | 46% | -1.01% |
| momentum | 20 days | 13 | -0.035 | -0.7 | 46% | -0.93% |
| relative_strength | 20 days | 13 | -0.044 | -0.8 | 38% | -0.97% |
| volatility | 20 days | 13 | -0.022 | -0.5 | 31% | -1.28% |
| liquidity | 20 days | 13 | +0.011 | 0.2 | 54% | +0.23% |
| price score (combined) | 20 days | 13 | -0.035 | -0.6 | 46% | -1.14% |

## Live ideas log (230 ideas logged)

| Factor | Horizon | Ideas | IC |
|---|---|---|---|
| score | 5 days | 205 | -0.141 |
| price_score | 5 days | 205 | +0.040 |
| news_score | 5 days | 205 | -0.245 |
| s_trend | 5 days | 205 | +0.012 |
| s_momentum | 5 days | 205 | +0.005 |
| s_relative_strength | 5 days | 205 | -0.180 |
| s_volatility | 5 days | 205 | +0.080 |
| s_liquidity | 5 days | 205 | -0.004 |
| sentiment | 5 days | 205 | -0.008 |
| score | 20 days | 130 | -0.289 |
| price_score | 20 days | 130 | -0.122 |
| news_score | 20 days | 130 | -0.223 |
| s_trend | 20 days | 130 | +0.008 |
| s_momentum | 20 days | 130 | -0.220 |
| s_relative_strength | 20 days | 130 | -0.246 |
| s_volatility | 20 days | 130 | +0.095 |
| s_liquidity | 20 days | 130 | +0.185 |
| sentiment | 20 days | 130 | -0.143 |

## Suggested price-score weights (NOT applied)

Rule: t ≥ 2 → ×1.25, t ≤ −1 → ×0.5, else unchanged; then scaled to the same total.

| Factor | Current | Suggested | Why |
|---|---|---|---|
| trend | 0.250 | 0.250 | no clear evidence either way |
| momentum | 0.312 | 0.312 | no clear evidence either way |
| relative_strength | 0.210 | 0.210 | no clear evidence either way |
| volatility | 0.048 | 0.048 | no clear evidence either way |
| liquidity | 0.180 | 0.180 | no clear evidence either way |

No change suggested this week.

Final-score mix stays {'price': 0.96, 'news': 0.16, 'insider': 0.05, 'history': 0.036, 'quality': 0.0437} until the live log has at least 30 scored ideas to judge the news score.

*One year of history is a small sample and markets change; treat these as hints, not proof. Rule-based analysis, not financial advice.*

## Automatic weight updates

Monthly, walk-forward (learn on older picks, test on the newest month), applied only if better, each weight moves at most 20% a month, auto-revert if the next month is worse.

- Weights in use since 2026-12-01: price parts {'trend': 0.25, 'momentum': 0.24, 'relative_strength': 0.2098, 'volatility': 0.12, 'liquidity': 0.18}, final mix {'price': 0.96, 'news': 0.16, 'insider': 0.05, 'history': 0.036, 'quality': 0.0437}
- 2026-12-01: **applied** (rank IC new -0.15 vs old -0.17) — beat the current weights on the newest picks
- 2026-11-02: **waiting** — 50 scored picks, need 60
- 2026-10-09: **waiting** — 0 scored picks, need 60

## Claude vs app: headline ratings

Does a stock's headline rating predict its return vs QQQ? Spearman rank correlation (IC) on the same cases (stocks both rated): above 0 = higher ratings were followed by better returns. Report only: weights change only through the monthly self-learning.

| Horizon | Rater | Cases | IC |
|---|---|---|---|
| 5 days | Claude | 600 | -0.01 |
| 5 days | App (VADER) | 600 | +0.02 |
| 20 days | Claude | 375 | +0.17 |
| 20 days | App (VADER) | 375 | -0.08 |
