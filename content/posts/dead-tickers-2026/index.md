---
title: "Putting Dead Tickers Back in the Backtest"
date: 2026-12-31T12:00:00+01:00
draft: false
math: true
ShowToc: true
TocOpen: false
tags: ["magic-formula", "quant-research", "survivorship", "backtest"]
summary: "A survivorship repair of the 2017–2026 Magic Formula panel: delisted names return while they traded, and the published books are rerun on that panel."
---

The [Magic Formula study](/posts/magic-formula-2026/) ranked NYSE and NASDAQ stocks from 2017 to 2026 and left one caveat in place: the price feed served companies that were still listed. Silicon Valley Bank, Twitter, Activision, and hundreds of other names that were ordinary holdings in those years never entered the book.

This repair puts those names back while they traded, sells a holding at the last open, and reruns the same Magic Formula books. The 30-name ranks still beat the S&P 500. The optimal concentrated 11-name book outcomes degraded slightly.

The code and notebook are in the [Magic Formula delisted experiment](https://github.com/ScarcitySquare/experiments/tree/main/magic-formula-delisted) on GitHub.

The Quality Base gate stays the same as the published study. At every annual rebalance, a stock needs `220` prior trading days, price at least `$5`, market cap at least `$500M`, 20-day median dollar volume at least `$5M`, 20-day volatility at most `70%`, `ROA >= 4%`, `ROE >= 10%`, `ROIC > 0`, and `EBIT / EV` in `(0, 1)`. Accounting numbers enter on the SEC filing date. Costs are `10 bps` per side. Sharpe and CAPM use a `4%` cash rate.

The live-ticker rerun matched the published study within a few tenths of a percent. Quality Base averaged `468` names, the same count as that post. Original MF Ann 30 printed `18.01%`, against `17.98%`. Our Ranking Ann 30 printed `19.53%`, against `19.31%`.

The repaired panel keeps delisted histories while they traded: `4,448` names and `3,004` sessions, from `2015-01-02` through `2026-12-11`. The test window still starts on `2017-01-03`. Quality Base on annual rebalance dates now averages about `510` names.

---

## Baseline 10-Year Scorecard

These are the repaired books, in the same scorecard as the Magic Formula post.

| Portfolio (`2017–2026`, `10 bps` TC) | Ann. Return | Ann. Vol | Sharpe | Max Drawdown | `$10k` Final | CAPM Alpha |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **S&P 500 (**`^GSPC`**)** | `12.19%` | `18.35%` | `0.50` | `-33.9%` | `$31,296` | `0.00%` |
| **NASDAQ-100 (**`^NDX`**)** | `18.44%` | `23.29%` | `0.67` | `-35.6%` | `$53,576` | `+4.74%` |
| **Quality Base EW (**`510` **avg.)** | `12.59%` | `20.90%` | `0.48` | `-40.9%` | `$32,404` | `+0.64%` |
| **Original MF (Ann 30)** | `18.52%` | `23.53%` | `0.67` | `-42.3%` | `$53,911` | `+6.07%` |
| **Our Ranking (Ann 30)** | `19.93%` | `23.66%` | `0.72` | `-41.9%` | `$60,652` | `+6.83%` |
| **Our Ranking (Ann 11)** | `23.29%` | `26.79%` | `0.77` | `-46.6%` | `$79,747` | `+9.62%` |

Our Ranking Ann 30 compounds at `19.93%` a year, with a `0.72` Sharpe and `+6.83%` CAPM alpha. Original MF Ann 30 compounds at `18.52%`. Both stay ahead of the S&P 500 and of Quality Base.

---

## Before and After

The live-ticker panel and the repaired panel use the same gate, the same ranks, and the same annual clock. The only change is whether a name that later left the exchange can still be held while it traded.

| Portfolio (`2017–2026`, `10 bps` TC) | Live Ann. | Repaired Ann. |
| --- | ---: | ---: |
| S&P 500 | `12.19%` | `12.19%` |
| Quality Base EW | `12.73%` | `12.59%` |
| Original MF (Ann 30) | `18.01%` | `18.52%` |
| Our Ranking (Ann 30) | `19.53%` | `19.93%` |
| Our Ranking (Ann 11) | `24.62%` | `23.29%` |

![Magic Formula books before and after the delisted-name repair](figures/live_vs_repaired_books.png)

The 30-name Magic Formula books rose when dead names returned. Original MF moved from `18.01%` to `18.52%`. Our Ranking moved from `19.53%` to `19.93%`. A live-ticker Magic Formula study was a slightly kinder sample. The ranking result survived the repair.

The concentrated book moved the other way. Our Ranking Ann 11 fell from `24.62%` to `23.29%`. Eleven names leave less room for a holding that later died.

Quality Base itself slipped from `12.73%` to `12.59%`. The eligible set grew from about `468` names to about `510`, and the equal-weighted store earned a little less.

![Quality Base size after dead names return](figures/quality_base_size.png)

---

## The Path

Averages hide what a missing name actually was. These three tapes are ordinary 2017 holdings that a live Yahoo download drops.

![Restored delisted tapes that a live Yahoo download drops](figures/restored_delisted_tapes.png)

- **SIVB** traded through the March 2023 failure. The restored tape ends on `2023-03-10`.
- **TWTR** ends on `2022-10-27`, the take-private.
- **ATVI** ends on `2023-10-12`, the Microsoft close.

A book that never sees these paths cannot lose money on them, and cannot earn the years they were still Quality Base names.

---

## Last-Open Exit

While a name trades, the daily return is close to close. On the last session, a holder who is still in the name sells at that day's open. The last-day return is last open divided by the previous close, minus one. After that date the returns stay missing, and the empty slot sits in cash until the next rebalance.

A cash deal ends at the last trade and marks to the cash price. A stock deal continues in the shares received. Delphi Technologies holders received `0.4307` BorgWarner shares on `2020-10-01`.

The repaired panel marks `428` names with a last-day flag.

---

## What Stays Out

The repair is usable, and it is incomplete. A missing name stays out when the tape cannot be tied to the company that traded.

- `BOLD` has no matching history for Boundless Bio. The later Boundless page is a successor listing.
- `FRC` has prices through `2023-05-01` and no First Republic CompanyFacts, so it stays out of Quality Base.
- `RAD`, `WIN`, `ENDP`, `JCP`, `MNK`, `ESV`, and `WFT` still lack a complete identity-checked tape.
- `MDR` is in the panel from `2015-01-02` through `2019-11-07`, before McDermott's last NYSE trade on `2020-01-17`. On the 2017, 2018, and 2019 annual rebalance dates it stayed out of Quality Base: ROA and ROE were below the gate, and 2019 volatility was also above `70%`.
- `SITC` continues the old `DDR` business, and missing volume keeps it out of the dollar-volume gate after `2018-10-11`.
- `70` delistings have prices and no usable SEC CompanyFacts, mostly foreign issuers and SPACs.

---

## Practical Conclusion

On this repair, Magic Formula still works. Our Ranking Ann 30 compounds at `19.93%`. The concentrated Ann 11 book is the one that paid for the missing names: `23.29%`, down from `24.62%` on the live panel.

The 30-name result from the earlier study survives a panel that includes the companies that later died, merged, or left the exchange. The survivorship cost shows up in the tighter book.

---

## Disclaimer

This post is research and education, not investment advice. Backtested results are not a forecast, and past performance does not predict future returns. Delisted-price sources change, truncate, and reuse tickers.
