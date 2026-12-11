# Weekly learning — 2026-12-11

Which factors predicted returns vs QQQ over the following 5 and 20 trading days? **IC** = rank correlation between a factor and the later excess return (+0.05 is useful, 0 is nothing, negative is the wrong way). **Spread** = how much the top 20% of stocks on the factor beat the bottom 20% on average. **t** above 2 means the result was consistent.

## History: price factors, last 12 months (no look-ahead)

| Factor | Horizon | Samples | IC | t | IC > 0 | Top–bottom spread |
|---|---|---|---|---|---|---|
| trend | 5 days | 51 | -0.005 | -0.2 | 51% | -0.07% |
| momentum | 5 days | 51 | -0.001 | -0.0 | 47% | +0.05% |
| relative_strength | 5 days | 51 | -0.016 | -0.6 | 51% | -0.22% |
| volatility | 5 days | 51 | -0.010 | -0.5 | 41% | -0.17% |
| liquidity | 5 days | 51 | -0.006 | -0.3 | 51% | -0.02% |
| price score (combined) | 5 days | 51 | -0.009 | -0.3 | 49% | -0.08% |
| trend | 20 days | 13 | +0.012 | 0.3 | 62% | +0.67% |
| momentum | 20 days | 13 | -0.001 | -0.0 | 54% | +1.04% |
| relative_strength | 20 days | 13 | -0.005 | -0.1 | 54% | +0.76% |
| volatility | 20 days | 13 | +0.026 | 0.7 | 46% | -0.39% |
| liquidity | 20 days | 13 | -0.035 | -1.0 | 46% | -0.37% |
| price score (combined) | 20 days | 13 | -0.001 | -0.0 | 62% | +0.75% |

## Live ideas log (205 ideas logged)

| Factor | Horizon | Ideas | IC |
|---|---|---|---|
| score | 5 days | 180 | -0.131 |
| price_score | 5 days | 180 | +0.027 |
| news_score | 5 days | 180 | -0.283 |
| s_trend | 5 days | 180 | +0.018 |
| s_momentum | 5 days | 180 | -0.027 |
| s_relative_strength | 5 days | 180 | -0.167 |
| s_volatility | 5 days | 180 | +0.116 |
| s_liquidity | 5 days | 180 | +0.006 |
| sentiment | 5 days | 180 | -0.038 |
| score | 20 days | 110 | -0.287 |
| price_score | 20 days | 110 | -0.110 |
| news_score | 20 days | 110 | -0.204 |
| s_trend | 20 days | 110 | +0.005 |
| s_momentum | 20 days | 110 | -0.241 |
| s_relative_strength | 20 days | 110 | -0.245 |
| s_volatility | 20 days | 110 | +0.149 |
| s_liquidity | 20 days | 110 | +0.203 |
| sentiment | 20 days | 110 | -0.149 |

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
| 5 days | Claude | 510 | +0.02 |
| 5 days | App (VADER) | 510 | -0.05 |
| 20 days | Claude | 300 | +0.19 |
| 20 days | App (VADER) | 300 | -0.11 |
