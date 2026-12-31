---
title: "Using Kronos and TimesFM-3 for stock price prediction"
date: 2026-12-31T13:00:00+01:00
draft: false
math: true
ShowToc: true
TocOpen: false
tags: ["magic-formula", "quant-research", "timesfm", "kronos", "backtest"]
summary: "TimesFM-3, Kronos, Fourier, and an expanding technicals Ridge on the repaired 2017–2026 Magic Formula panel."
---

The Magic Formula still works on a survivorship-repaired 2017–2026 panel: **Our Ranking** compounds at **19.93% a year** in a 30-stock annual book. Can pretrained time-series foundation models—**TimesFM-3** and **Kronos**—beat it, or even beat simple statistical baselines?

The code and notebook are in the [Kronos TimesFM experiment](https://github.com/ScarcitySquare/experiments/tree/main/kronos-timesfm) on GitHub.

Here is what happened when I tested them step by step. State-of-the-art time-series models are less useful for this 1-year ranking job than they first appear. **Kronos** and **TimesFM-3** can add alpha, and they still lose to a primitive Fourier extrapolation on correlation and to simple Magic Formula rankings on both correlation and high-rank usefulness. Correlation is not the whole result: several scores are U-shaped, so the usable part sits in the tails. Some low ranks beat the matching high ranks, but we can switch to a low rank only after completed holds support that switch. The raw forecast books mainly raise beta. The only book that beats the Magic Formula variants is a **rolling technicals Ridge regression (`20.07%`)**, the score that does not reuse the previous Magic Formula ranks. This study only scratches the surface of how these models can be applied, but I decided not to go beyond simple naive policies and rolling adjustments.

The delisted-ticker panel repair is covered in [Putting Dead Tickers Back in the Backtest](/posts/dead-tickers-2026/).

## The Bar to Beat

Every book is based on the same store: NYSE and NASDAQ stocks (including delisted names) passing the Quality Base gate (220 history days, price ≥ `$5`, market cap ≥ `$500M`, 20d median dollar volume ≥ `$5M`, 20d volatility ≤ 70%, ROA ≥ 4%, ROE ≥ 10%, ROIC > 0, EBIT/EV in (0, 1); accounting numbers entering on the SEC filing date). On annual rebalances from `2017-01-03` to `2026-12-11`, Quality Base averages **510** stocks. Costs are `10 bps` per side, Sharpe and CAPM use a 4% cash rate, and delisted names exit at their last open.

| Portfolio (`2017–2026`, `10 bps` TC) | Ann. Return | Ann. Vol | Sharpe | Max Drawdown | `$10k` Final | CAPM Alpha |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| S&P 500 | `12.19%` | `18.35%` | `0.50` | `-33.9%` | `$31,296` | `0.00%` |
| NASDAQ-100 | `18.44%` | `23.29%` | `0.67` | `-35.6%` | `$53,576` | `+4.74%` |
| Quality Base EW (`510` avg.) | `12.59%` | `20.90%` | `0.48` | `-40.9%` | `$32,404` | `+0.64%` |
| Original MF (`50% ROIC + 50% EBIT/EV`, Ann 30) | `18.52%` | `23.53%` | `0.67` | `-42.3%` | `$53,911` | `+6.07%` |
| Our Ranking (`25% ROA + 25% ROE + 50% E/P`, Ann 30) | `19.93%` | `23.66%` | `0.72` | `-41.9%` | `$60,652` | `+6.83%` |

Any price model has to beat **19.93%** 

## The Models and the Baselines

Every model follows the same rule: on a decision date, feed only candles up to that day’s close, forecast 252 daily closes (or 52 weekly closes), and score each stock by **predicted one-year return** (`forecast_close_1y / last_close - 1`). I tested each score alone (top 30 equal-weight, held 1 year) and as a blend of ranks. The blend starts from **Our Ranking**, the best Magic Formula variant in Section 1. Our Ranking already equal-weights two pieces—cheapness (`E/P`) and quality (`avg(ROA, ROE)`). The blend simply adds the model’s rank as a third piece and equal-weights all three: `1/3` cheapness + `1/3` quality + `1/3` model rank.

- **TimesFM-3** (`google/timesfm-3.0-pytorch`, 330M params): takes the last 400 daily closes plus OHLCV as past-only covariates (`use_znorm=True`, `make_positive=True`). Its public pretraining list has no individual US equity panel, though the synthetic mix is not fully auditable.
- **Kronos** ([arXiv:2508.02739](https://arxiv.org/abs/2508.02739)): a candlestick tokenizer + decoder-only Transformer pretrained on >12B K-line records (training window into early-to-mid 2024 with NASDAQ in-distribution, so 2017–mid-2024 is not clean out-of-sample). Ships as `mini` (4.1M / 2048 ctx), `small` (24.7M / 512 ctx), and `base` (102.3M / 512 ctx).
- **Fourier baseline:** fits up to 500 harmonics to the close history and extrapolates 252 days.
- **Expanding technicals Ridge:** an L2-regularized linear regression refitted at each origin on earlier dates whose 1-year holds have finished, using six day-of features (12-month momentum skipping the last month, 20d volatility, log market cap, dollar volume, 21d return, 63d return).

## Comparing Model Variants

First, I ran the same 30-name annual books on every candidate variant of both foundation models—**TimesFM-3** on either daily or weekly candles, and **Kronos** across it's open-weight size variants (`mini`, `small`, `base` across `daily` and `weekly` too). Every book still rebalances once a year on the Section 1 dates, and on each of those dates it uses the latest forecast already available. **Raw** ranks solely by the model’s predicted 1-year return. **Blend** starts from Our Ranking and adds the model rank as a third equal-weighted piece. The table reports both rank ends: the highest 30 names and the lowest 30 names.

| Model Variant | High raw Ann 30 | High blend Ann 30 | Low raw Ann 30 | Low blend Ann 30 |
| --- | ---: | ---: | ---: | ---: |
| **TimesFM-3 (daily)** | `15.56%` | `15.04%` | `11.92%` | `21.83%` |
| **TimesFM-3 (weekly)** | `15.43%` | `14.63%` | `14.31%` | `18.93%` |
| **Kronos mini (daily)** | `10.72%` | `15.45%` | `16.31%` | `18.56%` |
| **Kronos small (daily)** | `12.89%` | `16.15%` | `13.71%` | `16.83%` |
| **Kronos base (daily)** | `9.27%` | `15.93%` | `14.66%` | `16.23%` |
| **Kronos mini (weekly)** | `9.61%` | `14.51%` | `12.95%` | `16.60%` |
| **Kronos small (weekly)** | `9.93%` | `15.69%` | `14.50%` | `17.29%` |
| **Kronos base (weekly)** | `9.92%` | `15.51%` | `16.89%` | `17.38%` |

**Outcome & variant selection:**

1. **TimesFM-3: daily beats weekly on the high-rank books.** Daily high raw is `15.56%` versus weekly `15.43%`, and daily high blend is `15.04%` versus weekly `14.63%`.
2. **Kronos high-rank books stay weak at every size and frequency.** The best Kronos high raw book is `small` daily at `12.89%`, still far behind Our Ranking (`19.93%`). Scaling up to `base` gave the worst daily high raw return (`9.27%`).
3. **Why I selected Kronos mini:** Among the daily Kronos sizes, **mini** has the strongest low-rank books (`16.31%` raw / `18.56%` blend) and the longer `2048`-bar context.

Let's therefore carry **TimesFM-3 daily** and **Kronos mini daily** into the main comparison.

## Naive 30-Stock Books from 2017

Next, I ran the naive rule from `2017-01-03` on the selected daily variants and the other baselines: buy the **highest** 30 names every year with no peeking. **Raw** ranks only by the model’s predicted 1-year return. **Blend** adds that rank to Our Ranking. The table shows both books for TimesFM-3, Kronos mini, Fourier, and Tech Ridge.

| Book (`2017–2026`, `30` names) | Raw Ann 30 | Blend Ann 30 |
| --- | ---: | ---: |
| Fourier | `12.31%` | **`18.79%`** |
| Tech Ridge | `9.25%` | `16.75%` |
| Kronos mini | `10.72%` | `15.45%` |
| TimesFM-3 | `15.56%` | `15.04%` |

![Naive 30-name books from 2017, high ranks](figures/naive_books.png)

**Outcome:** Our Ranking still leads at `19.93%`. The simple **Fourier blend (`18.79%`, 0.69 Sharpe)** is the best model book and sits just above Original MF (`18.52%`). Fourier raw is `12.31%`, Tech Ridge raw is `9.25%`, and Kronos mini raw is `10.72%`. TimesFM-3 raw (`15.56%`) is a bit above its blend (`15.04%`). Every naive model book still trails Our Ranking. Every model degraded the "Our Score" baseline they aimed to improve.

## Context Hybrid

Kronos mini’s raw 1-year forecasts are weak on their own (`10.72%`), but its transformer still produces a 256-dimensional **context vector** at each bar. The **context hybrid** feeds that representation into TimesFM-3. I decided to compress the time-varying context sequence to 8 principal components with `StandardScaler + PCA(8)`, fit **once** on the 11 warmup origins (`2015-11-16` to `2016-12-27`)—after constant last-bar summaries were wiped out by TimesFM’s per-channel z-normalization—and pass those 8 channels into TimesFM-3 as extra past-only covariates. The hybrid is scored like the other models: predicted 1-year return, alone or blended, on the same annual rebalance dates.

I then ran that score on the same annual 30-name books, with both rank ends and both score types. **Raw** ranks only by the predicted 1-year return. **Blend** adds that rank to Our Ranking. High books buy the highest 30 names. Low books buy the lowest 30 raw names, or the highest 30 names after the model rank is inverted and blended.

| Score | High raw Ann 30 | High blend Ann 30 | Low raw Ann 30 | Low blend Ann 30 |
| --- | ---: | ---: | ---: | ---: |
| TimesFM-3 | `15.56%` | `15.04%` | `11.92%` | **`21.83%`** |
| Context hybrid | `16.41%` | `16.43%` | `14.10%` | `19.58%` |

**Outcome:** On the high-rank books, the context hybrid improves on TimesFM-3: raw rises from `15.56%` to **`16.41%`**, and blend rises from `15.04%` to `16.43%`. Low raw also improves, from `11.92%` to `14.10%`. The low-blend book moves the other way, from TimesFM-3’s **`21.83%`** to `19.58%`. The hybrid still trails Our Ranking (`19.93%`) on the high-rank books and inherits Kronos’s 2017–mid-2024 pretraining overlap.

## The U-Shape

After those annual books finished, I scored correlation on a separate live origin grid: daily origins every 21 trading days from 2017, using only candles available that day. On each origin I took the Spearman rank correlation between predicted 1-year return and the realized 1-year hold, then averaged those origin-level ICs. The same origins feed the 5% bins and the 20-bin charts (`0–5%` to `95–100%`).

![Spoiled 2017–2026: per-origin normalized score rank vs. 1-year return](figures/scatter_score_vs_return.png)

![Spoiled live-window score vs. 1-year return correlation](figures/spoiled_ic.png)

Gray bars are the previous scores, Our Ranking and Original MF. The other bars are the model scores.

Three lessons jumped out:

1. **Whole-universe IC misleads a 30-stock book.** Price-level correlation is a trap , and even per-origin Spearman IC weights all ~510 stocks equally while a 30-stock book buys only ~6%. Fourier alone has the highest forecast IC (`+0.034`) yet loses at the top 5% (`−1.47%` alpha).
2. **Correlation is not the whole result, because several payoffs are U-shaped.** On the 20-bin chart, price models tend to pay at the extremes and lose in the middle. That shape limits a useful book to the tails. Mean-reversion lifts beaten-down names in the **lowest 5%** (Kronos `+2.84%`, Tech Ridge `+3.36%`), while narrow trend winners lift the **highest 5%** (TimesFM-3 `+2.26%`). Opposite-pulling tails cancel TimesFM-3’s IC toward zero (`−0.0005`). Fourier’s IC (`+0.034`) beats TimesFM-3 and Kronos mini, and Our Ranking’s IC (`+0.024`) plus its highest-5% alpha (`+7.55%`) beat both foundation models on correlation and on high-rank usefulness.
3. **Tech Ridge has the strongest magnitude correlation (`IC −0.069`), and it points to the low end.** The fit itself is positively aligned with the past: on the completed holds it trains on, predicted and realized 1-year returns have mean IC about `+0.10`. The live score then ranks the next year the other way. The published Ridge score lines up with 20-day volatility (`+0.43` rank correlation) and leans against 12-month momentum (`−0.25`). Those feature-to-return links change sign across the decade: momentum’s live IC is positive in 2017–2019 and 2023–2025, and negative in 2020–2022. Ridge refits only after a hold has finished, so its weights still carry the previous stretch of history. That lag is part of the negative live IC. It is not the whole story: live momentum IC is only `+0.013` on average, and Ridge IC stays negative even on origins where the momentum sign matches the training window. The paying tail is the **lowest 5%** (`+3.36%` alpha vs. `−0.42%` at the top).

| Score (Alone) | Mean 1-yr IC | Lowest 5% alpha | Highest 5% alpha |
| --- | ---: | ---: | ---: |
| Our Ranking | `+0.024` | `−1.09%` | `+7.55%` |
| Fourier | `+0.034` | `−1.23%` | `−1.47%` |
| TimesFM-3 | `−0.0005` | `+0.63%` | `+2.26%` |
| Context hybrid | `−0.004` | `+0.14%` | `+1.83%` |
| Kronos mini | `−0.022` | `+2.84%` | `−1.47%` |
| Tech Ridge | `−0.069` | `+3.36%` | `−0.42%` |

![Spoiled 5% bins: where each score actually paid](figures/bins_5pct.png)

The tail charts below keep raw scores and blends on separate axes. Each bar is the mean 1-year hold alpha of a 30-name portfolio on the yearly rebalance dates from `2017-01-03` through `2025-01-08`. Blue labels are the naive high ranks, gray marks Our Ranking on the blend chart and raw E/P, ROA, and ROE on the raw chart, and red labels are the low ranks already tested in Section 3.

![Raw scores: highest 30 vs. lowest 30 alpha at yearly rebalances](figures/two_tail_payoff_raw.png)

![Blend scores: 30-name alpha of high vs. low ranks at yearly rebalances](figures/two_tail_payoff_blend.png)

On raw TimesFM-3, the highest 30 still leads the lowest 30 (`+5.42%` vs. `−3.89%`). On the TimesFM-3 blend, the low-rank 30 leads (`+7.77%` vs. `+2.49%`), which is the same direction as the Section 3 low-blend book (`21.83%` vs. `15.04%`). That `+7.77%` is mean 1-year hold alpha versus the S&P 500; the Section 3 book’s `+9.01%` is CAPM alpha on the annual book.

**What I did next:** Those diagnostics gave us a concrete move: build a non-spoiled rolling rule to pick `high` vs. `low` without peeking.

**How we use the scores from here:** TimesFM-3, Kronos mini, Fourier, and the context hybrid are simple predictions. Each one reads a price history and scores a stock by predicted 1-year return. Those forecasts never see cheapness or quality, and Our Ranking already combines those two ranks. I therefore use the simple predictions as blends: Our Ranking stays, and the forecast rank is the third equal piece.

Tech Ridge is a different score. It is a walk-forward regression of the same 1-year return the book holds, refit on earlier completed holds, using technical features only. The selected policy ranks on that raw Ridge score and chooses the high end or the low end. The rolling rule compares completed holds of the raw high sleeve and the raw low sleeve, so the book it selects is that same raw sleeve. Ridge was fit to rank the Quality Base cross-section on technicals, and the selected policy keeps that raw technical rank.

## Rolling Policy Adjustments

To test whether a model can find its paying tail without peeking at 2017–2026 outcomes (and without relying on a thin pre-2017 warmup prior), every selected book simply **starts on `high` (naive)** in 2017 and waits for **12 completed live 1-year holds** (`2019-01-04` onward). From that date forward, each annual rebalance switches between `high` and `low` only if the other extreme leads on completed live holds. Simple predictions then blend the selected sleeve with Our Ranking. Tech Ridge holds the selected raw sleeve.

| Model (selected policy, `30` names) | Policy | Naive Ann | Rolling Ann | Rolling Sharpe |
| --- | --- | ---: | ---: | ---: |
| **Tech Ridge** | Raw | `9.25%` | **`20.07%`** | `0.76` |
| TimesFM-3 | Blend | `15.04%` | `17.85%` | `0.65` |
| Context hybrid | Blend | `16.43%` | `17.51%` | `0.62` |
| Fourier | Blend | `18.79%` | `16.47%` | `0.61` |
| Kronos mini | Blend | `15.45%` | `15.60%` | `0.56` |

**Outcome:** Some low ranks are more useful than the matching high ranks. TimesFM-3 low blend reaches `21.83%` in Section 3, and Tech Ridge’s paying tail is the low end. Let's stay cautious about starting on those low ranks: ten years is thin evidence for a permanent invert. Every book therefore starts on `high`, and it switches only when completed live holds favor the other end. In most cases that live switch is not enough. TimesFM-3 blend rises from `15.04%` to `17.85%`, Context hybrid blend rises from `16.43%` to `17.51%`, Kronos mini blend moves from `15.45%` to `15.60%`, and Fourier blend falls from `18.79%` to `16.47%`. Those four blends still trail Our Ranking (`19.93%`). **Raw Tech Ridge** is the exception: it stays on `high` through 2020, flips to **`low` on `2021-01-05`** purely on completed live holds, and reaches **`20.07%` / `0.76` Sharpe**.

## Alpha, Beta, and the 2024–2026 Fade

Full-window CAGR hides *when* a strategy worked. In 2024, Our Ranking Ann 30 returned `+1.9%` against the S&P 500’s `+23.3%`, and its 2024–2026 CAPM alpha dropped to `+0.35%`.

The three charts below follow the selected policies: simple-prediction blends and raw rolling Tech Ridge, with Our Ranking as the bar. Each point is a trailing 252-day statistic, then smoothed with a 63-session average. Alpha and beta are CAPM figures versus the S&P 500. The gains chart also shows the S&P 500.

![Selected policies: smoothed rolling alpha](figures/rolling_alpha_selected.png)

![Selected policies: smoothed rolling beta](figures/rolling_beta_selected.png)

![Selected policies: smoothed trailing 1-year gains](figures/rolling_1y_gains_selected.png)

Our Ranking’s trailing alpha falls through 2024 and 2025, into the `−15%` to `−20%` area, then recovers. Raw rolling Tech Ridge keeps positive trailing alpha through that fade, and its trailing beta drops toward `0.5` in 2023–2024 and toward `0.3` at the end of the window. The simple-prediction blends follow Our Ranking more closely: their trailing alpha also goes negative in 2024–2025, and their beta stays nearer `1`.

The later window is short, so it is too early to say the market became less predictable after the AI boom. The backtest does not show that fade. Mean 1-year return dispersion on the live origins rises from `0.32` in 2017–2019 to `0.40` in 2023–2025, and later books still produce alpha. What faded is Magic Formula alpha, from `+8.77%` in 2017–2021 to `+0.35%` in 2024–2026.

| Book (`30` names) | Full Ann | Full α | Beta | 2024–2026 Ann | 2024–2026 α |
| --- | ---: | ---: | ---: | ---: | ---: |
| S&P 500 | `12.19%` | `0.00%` | `1.00` | `14.32%` | `0.00%` |
| Our Ranking Ann 30 | `19.93%` | `+6.83%` | `1.10` | `13.34%` | `+0.35%` |
| Original MF Ann 30 | `18.52%` | `+6.07%` | `1.06` | `11.60%` | `−0.84%` |
| TimesFM naive alone 30 | `15.56%` | `+2.81%` | `1.16` | `23.27%` | `+7.05%` |
| Context hybrid rolling alone 30 | `16.92%` | `+4.00%` | `1.22` | `25.01%` | `+8.48%` |
| Tech Ridge rolling alone 30 | `20.07%` | `+8.45%` | `0.90` | `23.85%` | `+10.74%` |
| Fourier naive blend 30 | `18.79%` | `+6.39%` | `1.04` | `9.95%` | `−2.08%` |
| Kronos mini rolling alone 30 | `12.16%` | `+0.50%` | `1.20` | `7.55%` | `−7.44%` |

**Outcome:** The carried books are the simple-prediction blends and raw rolling Tech Ridge. The TimesFM-3, context-hybrid, and Kronos rows in this table are the raw forecast books. They show the recent TimesFM result and the beta of a pure forecast book. Raw **TimesFM-3** returns `23.27%` in 2024–2026 with `+7.05%` alpha, ahead of Our Ranking’s `13.34%` and `+0.35%` alpha. The carried TimesFM-3 rolling blend is closer to Our Ranking in that window: `14.28%` and `+1.06%` alpha. Raw TimesFM-3, Kronos mini, and the context hybrid take higher beta (`1.16–1.22`) than Our Ranking (`1.10`). That higher beta is the main portfolio effect of using a time-series forecast on its own. **Rolling Tech Ridge** is the carried Ridge book: `20.07%` over 2017–2026, beta `0.90`, and `+10.74%` alpha with beta `0.74` in 2024–2026.

## Practical Conclusion & Limits

1. **State-of-the-art time-series prediction models are less useful here than they first appear.** Kronos and TimesFM-3 can add alpha: the naive blend books have CAPM alpha of `+3.96%` and `+2.53%`. They still lose to Fourier on correlation (`+0.034` versus `−0.022` and `−0.0005`) and to Our Ranking on correlation (`+0.024`) and on high-rank usefulness (highest 5% alpha `+7.55%` versus TimesFM-3 `+2.26%` and Kronos mini `−1.47%`).
2. **TimesFM-3 is recently more useful than Magic Formula, and the longer window does not support replacing Magic Formula with it.** Raw TimesFM-3 returns `23.27%` in 2024–2026 with `+7.05%` alpha, while Our Ranking returns `13.34%` with `+0.35%` alpha. Over 2017–2026 the raw TimesFM-3 book is `15.56%` and the rolling blend is `17.85%`, both behind Our Ranking’s `19.93%`. Kronos context helps only a little: the hybrid’s high raw book is `16.41%` against TimesFM-3’s `15.56%`, and the hybrid rolling blend (`17.51%`) stays behind the TimesFM-3 rolling blend.
3. **It is too early to say the market became less predictable after the AI boom, and this backtest does not show that.** Later 1-year return dispersion is higher, and later books still find alpha. Magic Formula alpha is what faded.
4. **Correlation is not the whole result.** Several scores are U-shaped, so a 30-name book can use the tails and still see a weak full-universe IC.
5. **Some low ranks beat the matching high ranks, and we do not start on them.** TimesFM-3 low blend reaches `21.83%`. The live rule starts on high ranks and switches only after completed holds favor the low end. For TimesFM-3, Kronos, Fourier, and the context hybrid, that switch still leaves the blend behind Our Ranking.
6. **Rolling raw Tech Ridge is the only book that beats the Magic Formula variants** (`20.07%` versus `19.93%`). It ranks on technicals alone. In the rolling setting it keeps alpha after Magic Formula fades (`+10.74%` in 2024–2026) and lowers beta (`0.90` over the full window, `0.74` in 2024–2026).
7. **Raw time-series forecast books mainly raise beta.** TimesFM-3 beta is `1.16`, Kronos mini rolling beta is `1.20`, and context hybrid rolling beta is `1.22`, against Our Ranking’s `1.10`. Higher beta is a poor trade for an active portfolio.

**Limits:** Ten years, one country, one quality gate, `10 bps` costs, and an annual clock. Kronos pretraining overlaps 2017–mid-2024, and TimesFM-3’s synthetic pretraining mix is not fully auditable. Supervised ML classifiers (SVM, Random Forest, XGBoost) trained on top of these signals are left for a future post.

This post is research and education, not investment advice. Past returns leave the next decade open.
