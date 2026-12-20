---
title: "Does the Magic Formula Still Work? As of Late 2026"
date: 2026-12-17T12:00:00+01:00
draft: false
math: true
ShowToc: true
TocOpen: false
tags: ["magic-formula", "quant-research", "factor-investing", "backtest"]
summary: "A 10-year zero-lookahead evaluation (2017–2026) of Joel Greenblatt’s Magic Formula across 4,022 NYSE and NASDAQ stocks, comparing ranks vs. raw normalized scores and searching for the theoretical optimum."
---

In 2005, Joel Greenblatt’s *The Little Book That Beats the Market* offered retail and quantitative investors a very simple rule: rank stocks on quality and valuation, buy the top 30 names equal-weighted, and hold them for one year. That's it.

Does the 2005 arithmetic rule still hold up after two decades?

It's easy to find screeners online — which I consider to be great tools — but concrete evaluations are rather rare, so here is my honest take.

A video version of this study is on YouTube: **[Does the Magic Formula Still Beat the Market? (2017–2026 Backtest)](https://youtu.be/SNKRYjuQVtw)**.

To answer it without lookahead bias, I started from the full NYSE and NASDAQ tradable universe and removed incomplete entries, leaving `4,022` tickers with complete price history and SEC EDGAR XBRL filings. At every rebalance date, all `4,022` stocks are dynamically re-screened using only past prices and SEC reports already filed on or before that trade date, with `0.10%` transaction costs applied per trade:

- **Trading history:** at least `220` prior trading days
- **Price & liquidity:** `Price >= $5`, 20-day median dollar volume `>= $5M`
- **Size & volatility:** `Market Cap >= $500M`, 20-day annualized volatility `<= 70%`
- **Profitability:** `ROA >= 4%`, `ROE >= 10%`, `ROIC > 0`
- **Positive operating earnings:** `EBIT / EV > 0`

On average, `468` stocks pass this gate per rebalance.

*(Methodological caveat: while accounting lookahead and personal watchlist bias are eliminated, our* `yfinance` *price feed only serves currently active tickers, so companies delisted between 2017 and 2026 are absent from the sample.)*

---

## Baseline 10-Year Scorecard

I tested two 50/50 Quality + Valuation variants inside the exact same `468`-stock Quality Base:

- **Original Magic Formula (**`OG`**):** `50% rank(ROIC) + 50% rank(EBIT / EV)`
- **Alternative Ranking (**`Our`**):** `25% rank(ROA) + 25% rank(ROE) + 50% rank(E / P)`

| Portfolio (`2017–2026`, `10 bps` TC) | Ann. Return | Ann. Vol | Sharpe | Max Drawdown | `$10k` Final | CAPM Alpha |
| ------------------------------------ | ----------: | -------: | -----: | -----------: | -----------: | ---------: |
| **S&P 500 (**`^GSPC`**)**            | `12.19%`    | `18.35%` | `0.50` | `-33.9%`     | `$31,296`    | `0.00%`    |
| **NASDAQ-100 (**`^NDX`**)**          | `18.44%`    | `23.29%` | `0.67` | `-35.6%`     | `$53,576`    | `+4.74%`   |
| **Quality Base EW (**`468` **avg.)** | `12.74%`    | `21.20%` | `0.48` | `-41.3%`     | `$32,837`    | `+0.39%`   |
| **Original MF (Ann 30)**             | `17.98%`    | `23.99%` | `0.64` | `-41.5%`     | `$51,541`    | `+5.35%`   |
| **Our Ranking (Ann 30)**             | `19.31%`    | `23.74%` | `0.69` | `-42.0%`     | `$57,580`    | `+6.16%`   |

The equal-weighted Quality Base tracks the S&P 500 almost one-for-one, confirming that the excess return comes from the Magic Formula ranking rather than universe selection. Standalone, the formula does not beat the NASDAQ-100 on raw return or March 2020 drawdown; instead, it acts as rate-hike regime insurance.

---

## The Path

Averages hide what it actually felt like to hold the book. The calendar-year table tells the real story.

| Year | S&P 500 | NASDAQ-100 | Quality Base | Original MF | Our Ranking |
|---|---:|---:|---:|---:|---:|
| `2017` | `+18.4%` | `+30.2%` | `+22.4%` | `+29.4%` | `+31.8%` |
| `2018` | `-6.2%` | `-1.0%` | `-10.1%` | `+1.6%` | `-3.9%` |
| `2019` | `+28.9%` | `+38.0%` | `+34.3%` | `+34.2%` | `+40.2%` |
| `2020` | `+16.3%` | `+47.6%` | `+25.1%` | `+29.0%` | `+32.1%` |
| `2021` | `+26.9%` | `+26.6%` | `+27.4%` | `+32.7%` | `+41.7%` |
| `2022` | `-19.4%` | `-33.0%` | `-13.9%` | `-6.9%` | `-13.4%` |
| `2023` | `+24.2%` | `+53.8%` | `+24.2%` | `+42.7%` | `+39.7%` |
| `2024` | `+23.3%` | `+24.9%` | `+6.7%` | `0.0%` | `+1.6%` |
| `2025` | `+16.4%` | `+20.2%` | `+9.3%` | `+14.9%` | `+18.3%` |
| `2026` | `+3.2%` | `+4.2%` | `+11.8%` | `+11.7%` | `+19.1%` |

`2022` is the year that separates the formula from the NASDAQ-100: when rates rose and expensive growth stocks broke, the Original Magic Formula held up far better (`-6.9%` vs. `-33.0%`). That cushion did not appear in early `2020`, when the COVID liquidity shock hit mid-caps harder peak-to-trough (`-41.5%` vs. `-28.0%`).

Because the Original book is roughly as volatile as the NASDAQ-100 yet has a `0.71` daily correlation with it, a plain `50/50` blend smooths the ride—compounding at `18.7%/yr` with a `0.71` Sharpe and cutting worst drawdown to `-34.5%`.

---

## About the Parametrization

To see whether one ratio is doing all the work, I tested each signal on its own. Valuation clearly drives most of the return, while quality acts as a guardrail that keeps debt-heavy value traps out of the book.

![Single ratios versus the combined rules](figures/single_ratios.png)

The same split appears in cross-sectional rank correlations before any portfolio is formed. Over a single quarter, cheapness has no reliable link to forward returns; over a full year, every fundamental signal turns positive.

![Rank correlation with the next return, quarter versus year](figures/horizon_ic.png)

A slow fundamental signal does not survive rapid trading. Both rankings perform best when held for the full year and give back several percentage points a year when refreshed every few weeks. Sweeping book size from `20` to `40` stocks shows a stable plateau rather than a lucky `30`-stock peak, with Our Ranking slightly favoring tighter concentration.

![Book size and refresh rate](figures/sweeps_size_and_speed.png)

---

## Predictors' Predictive Power

Those rank-correlation bars rely on percentile ranks—next, let's test whether ranking itself discards signal compared to raw normalized scores. Greenblatt converts `ROIC` and `EBIT/EV` into cross-sectional percentile ranks (`0` to `1`) so extreme accounting outliers cannot hijack the composite score.

To compare both approaches fairly, I pooled non-overlapping 1-quarter and 1-year observations and tested:

- **Combined clipped $z$-scores (**`OG_Z`**,** `Our_Z`**):** each ratio standardized cross-sectionally, clipped at `±3σ`, and blended using the same `50/50` and `25/25/50` weights.
- **Combined percentile ranks (**`OG_Rank`**,** `Our_Rank`**):** the standard uniform `0–1` rank blends.

![Combined Normalized Z-Scores and Combined Ranks vs Forward Returns](figures/scatter_combined_z_vs_rank.png)

Two structural patterns show up immediately:

1. **Ranks are a useful concept—and we indeed see strong outcomes in the top decile (**`D10`**).**

   Sorting the eligible pool into 10 equal-sized deciles at each rebalance (`D1` = lowest combined rank, `D10` = highest combined rank) shows `D10` cleanly separating from the rest of the pack, especially at the 1-year horizon (`0.60–0.66` Sharpe). Quarterly rebalancing is noticeably weaker across both variants, confirming that mispricing needs a full year to mean-revert.

![10-Decile Performance Breakdown Across 1Q and 1Y Horizons](figures/deciles_1q_vs_1y.png)

2. **However, raw (normalized) scores have much higher linear predictive power—making them far more useful for any active trading strategy.**

   At the 1-year horizon, clipped $z$-scores show more than double the linear correlation of percentile ranks (`r = +0.041`, $p \le 0.01$ vs. `r = +0.018–0.019`, $p > 0.22$). Percentile ranking flattens the right tail, treating a deeply undervalued, ultra-high-ROIC business almost the same as one just inside the top decile. Equal-weighted top-30 rank portfolios still work for a passive annual basket, but for any active strategy that sizes positions by conviction, raw normalized scores preserve crucial magnitude information.

---

## What the Market Already Explains

Beating the S&P 500 is one thing; doing something *different* from known market tilts is another. To test whether the Magic Formula is merely repackaging small-cap and value exposure, I built four long-short style benchmarks directly inside our eligible pool—rebalanced every `21` trading days by going long the top `30%` and short the bottom `30%` equal-weighted:

- `SMB`**:** small minus big, sorted by market cap.
- `VAL`**:** high `EBIT / EV` minus low.
- `QUAL`**:** high `ROIC` minus low.
- `MOM`**:** 12-month winners minus losers, skipping the most recent month.

These are homemade measures from our own universe rather than published Ken French factors (the Magic Formula portfolios themselves remain long-only). I then regressed each portfolio's daily excess return against those four style series plus the S&P 500 excess return (`MKT`).

![Style tilts and the alpha the five factors leave behind](figures/factor_attribution.png)

Together, those five factors reproduce roughly `87%–88%` of daily return variance (`R²`), driven by value, size, and quality tilts with near-zero momentum exposure. Even after subtracting those five exposures, the regression intercept—the annualized residual **alpha**—remains substantial (`+4.1%/yr` for Original MF and `+5.3%/yr` for Our Ranking).

Splitting the decade in half on a plain S&P 500 CAPM regression shows that excess return compressed during the mega-cap tech era (`2022–2026`), though it remained solidly positive in both halves. Over trailing `252`-day windows, as rolling alpha cooled, **inverse beta (**`1/β`**)**—where beta measures how much the portfolio moves for a `1%` S&P 500 move—climbed from `0.82` (beta `~1.22`) to `1.37` (beta `~0.73`), meaning the book became *less* sensitive to index swings just as concentration peaked.

![CAPM alpha by half decade, and rolling alpha with inverse beta](figures/rolling_alpha_beta.png)

Three structural frictions help explain why this gap hasn't been arbitraged away: few institutional managers can endure a `-41.5%` drawdown without client outflows; `$500M` mid-caps lack the liquidity for mega-funds to deploy size; and the profitability screen filters out the debt-heavy traps that break naive value screens.

---

## Looking for the Theoretical Optimum

Fitting to realized returns aside, combining the best predictors and sweeping across portfolio concentration (`N = 1..40`) and rebalance speed (`63d, 126d, 252d`) inside the zero-lookahead pool pinpoints the risk-adjusted optimum: `Our` (`25% ROA + 25% ROE + 50% E/P`) rebalanced annually into a concentrated **Top 11** book, closely followed by the five-signal `High-Conviction` blend at **Top 14**.

*(Sweeping down to* `N = 1` *confirms that* `N = 10–15` *is the true Sharpe plateau and shows rank correlation extending into the top tail: pushing below* `N = 5` *can slightly lift raw return, but single-stock crash risk spikes—all the way to* `-78.8%` *MaxDD at* `N = 1` *on* `High-Conviction`*. Ultra-concentrated books belong to an active regime managing single-stock risk rather than a mechanical screen.)*

![Theoretical Optimum and 50/50 NDX Blend vs S&P 500 and NASDAQ-100](figures/theoretical_optimum_vs_indices.png)

| Strategy (`2017–2026`, `10 bps` TC)          | Ann. Return | Ann. Vol | Sharpe | Max Drawdown | `$10k` Final | CAPM Alpha |
| -------------------------------------------- | ----------: | -------: | -----: | -----------: | -----------: | ---------: |
| **S&P 500 (**`^GSPC`**)**                    | `12.19%`    | `18.35%` | `0.50` | `-33.9%`     | `$31,296`    | `0.00%`    |
| **NASDAQ-100 (**`^NDX`**)**                  | `18.44%`    | `23.29%` | `0.67` | `-35.6%`     | `$53,576`    | `+4.74%`   |
| **Original MF (Ann 30)**                     | `17.98%`    | `23.99%` | `0.64` | `-41.5%`     | `$51,541`    | `+5.35%`   |
| **Our Ranking (Ann 30)**                     | `19.31%`    | `23.74%` | `0.69` | `-42.0%`     | `$57,580`    | `+6.16%`   |
| **Theoretical Opt (**`252d`**,** `N=11`**)** | `24.70%`    | `26.95%` | `0.81` | `-46.6%`     | `$89,263`    | `+10.72%`  |
| **50/50 Opt + NDX Blend**                    | `22.08%`    | `23.31%` | `0.80` | `-36.8%`     | `$72,342`    | `+7.73%`   |

*(Two caveats apply: tuning predictor weights and* `N = 11` *over 2017–2026 is an in-sample upper bound rather than an out-of-sample guarantee, and concentrating into 11 stocks amplifies single-stock and liquidity drawdown risk.)*

---

## Practical Conclusion

The magic in the formula remains. Even in modern markets, pairing business quality with valuation and holding for a full year generates substantial excess return over the eligible universe. Percentile ranks are a clean, outlier-safe way to build a passive annual top-30 basket, while raw normalized scores preserve tail magnitude and offer stronger linear predictive power for active sizing.

Rather than a replacement for broad indices, the Magic Formula works best as an optional equity diversifier alongside standard tools like index funds or bonds - and paired with a growth index like the NASDAQ-100, it lifts risk-adjusted return while cushioning rate-hike drawdowns.

---

## Video and contact

- Channel: [ScarcitySquare on YouTube](https://www.youtube.com/@ScarcitySquare)
- Related video: [Does the Magic Formula Still Beat the Market? (2017–2026 Backtest)](https://youtu.be/SNKRYjuQVtw)
- Contact: [contact@scarcitysquare.com](mailto:contact@scarcitysquare.com)

---

## Disclaimer

This post is research and education, not investment advice. Backtested results are not a forecast, and past performance does not predict future returns. The sample has known limits, including survivorship bias from using currently listed tickers.
