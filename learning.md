# Weekly learning — 2026-12-04

Which factors predicted returns vs QQQ over the following 5 and 20 trading days? **IC** = rank correlation between a factor and the later excess return (+0.05 is useful, 0 is nothing, negative is the wrong way). **Spread** = how much the top 20% of stocks on the factor beat the bottom 20% on average. **t** above 2 means the result was consistent.

## History: price factors, last 12 months (no look-ahead)

| Factor | Horizon | Samples | IC | t | IC > 0 | Top–bottom spread |
|---|---|---|---|---|---|---|
| trend | 5 days | 51 | -0.008 | -0.3 | 49% | -0.10% |
| momentum | 5 days | 51 | -0.008 | -0.3 | 45% | -0.02% |
| relative_strength | 5 days | 51 | -0.022 | -0.8 | 49% | -0.30% |
| volatility | 5 days | 51 | -0.010 | -0.5 | 41% | -0.19% |
| liquidity | 5 days | 51 | -0.003 | -0.2 | 51% | +0.02% |
| price score (combined) | 5 days | 51 | -0.013 | -0.5 | 47% | -0.15% |
| trend | 20 days | 13 | -0.039 | -0.8 | 31% | -0.94% |
| momentum | 20 days | 13 | -0.049 | -0.9 | 38% | -1.07% |
| relative_strength | 20 days | 13 | -0.043 | -0.9 | 31% | +0.06% |
| volatility | 20 days | 13 | -0.007 | -0.2 | 31% | -0.98% |
| liquidity | 20 days | 13 | +0.005 | 0.1 | 62% | +0.37% |
| price score (combined) | 20 days | 13 | -0.044 | -0.8 | 31% | -0.59% |

## Live ideas log (180 ideas logged)

| Factor | Horizon | Ideas | IC |
|---|---|---|---|
| score | 5 days | 155 | -0.178 |
| price_score | 5 days | 155 | +0.036 |
| news_score | 5 days | 155 | -0.271 |
| s_trend | 5 days | 155 | +0.004 |
| s_momentum | 5 days | 155 | +0.005 |
| s_relative_strength | 5 days | 155 | -0.124 |
| s_volatility | 5 days | 155 | +0.076 |
| s_liquidity | 5 days | 155 | -0.015 |
| sentiment | 5 days | 155 | -0.112 |
| score | 20 days | 85 | -0.272 |
| price_score | 20 days | 85 | -0.151 |
| news_score | 20 days | 85 | -0.140 |
| s_trend | 20 days | 85 | -0.049 |
| s_momentum | 20 days | 85 | -0.270 |
| s_relative_strength | 20 days | 85 | -0.225 |
| s_volatility | 20 days | 85 | +0.180 |
| s_liquidity | 20 days | 85 | +0.160 |
| sentiment | 20 days | 85 | -0.281 |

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
| 5 days | Claude | 480 | +0.02 |
| 5 days | App (VADER) | 480 | -0.05 |
| 20 days | Claude | 270 | +0.19 |
| 20 days | App (VADER) | 270 | -0.14 |
