# From a digital payoff to a historical test

[Overview](README.md) · [Research library](library.md)

## Why move from Polymarket to Kalshi?

The [original reading](references.md) helped turn my trading observations into testable questions. The first studies used [five-minute Bitcoin markets on Polymarket](studies/polymarket.md). Several experiments found small directional patterns in historical quotes. Once we accounted for spreads, fees and missing observations, the conclusions often changed. That raised a more basic question. Could we reconstruct what the market actually offered at each point in time?

We chose Kalshi, a major US prediction market exchange, for the next stage. We expected more usable liquidity and wanted a longer, more consistent record of quotes, trades and official settlement outcomes. Three features made its Bitcoin series a good fit for systematic research.

| Requirement | Evidence from the study | Why it mattered |
| --- | --- | --- |
| Observable liquidity | Across 5,696 markets, median official volume was 3.37 million contracts per market. When two-sided quotes were valid, the median spread was 1.0¢ and the median size on the thinner side at the best quote was 2,078 contracts. | We could compare a forecast with the prices and sizes displayed in the historical record. [Depth study](notes/displayed-depth.md) |
| Data coverage and consistency | The initial 60 days contained 3.48 billion order book rows and 243 million trade records. The reference audit matched all 11,392 opening and closing values. | Repeated contracts made it possible to compare results across dates and reconcile outcomes. [Data checks](notes/reference-continuity.md) |
| A market suited to automation | Standardized contracts repeat through the day. Kalshi provides [programmatic market access](https://docs.kalshi.com/welcome) and [streaming order book updates](https://docs.kalshi.com/websockets/orderbook-updates). | A research system can observe many markets consistently, record missing quotes and test whether a result survives delay. |

The samples cover different dates, durations and settlement conventions. They support a choice of research dataset. A venue-wide liquidity ranking would require comparable contracts observed at the same time. Even on Kalshi, valid two-sided quotes were present in only **26.8% of final-minute seconds**.

## Start with the payoff

A YES contract in the series studied paid **one dollar** if the closing BTC reference was at least the opening target and **zero** otherwise. NO paid the complement. Economically, YES behaves like a cash-or-nothing digital call. A large win in BTC and a narrow win pay the same dollar.

The contract settles against an average. A last-tick BTC chart alone cannot tell you what it is worth. We worked through three questions.

1. **Where is BTC relative to the target?** The same price change can have a large effect on the chance of crossing a nearby target and very little effect far from it.
2. **How much uncertainty remains?** Time and volatility affect how much the final reference can still move. During the averaging period, some observations are already fixed. The rest remain uncertain.
3. **Does the estimate improve on the market?** We compared probabilities with official outcomes on the same contracts and used the quote midpoint as a benchmark. A more complex forecast can lose to that simple benchmark. [Forecast comparisons](notes/forecast-comparison.md)

**Pricing and forecasting answer different questions.** A textbook digital option is worth the discounted expected payout under a risk-neutral distribution. For our forecasting test, we wanted the real-world chance of settlement. With a one-dollar payout, that probability also gives the expected cash payoff in dollars. The market midpoint was a useful forecast benchmark, but nobody was guaranteed a trade there.

**The strategy test starts at the available price.** We asked whether the expected payout could cover the price a buyer would face and the fees, then checked the result against outcomes. Quotes could change or disappear before an order arrived. A rare reversal could erase many small gains. Those two failure modes motivated different experiments.

## Could a richer forecast beat the midpoint?

We scored four probability forecasts against official outcomes on the same 4,999 eligible contracts. The Brier score is the mean squared difference between a forecast and the eventual zero or one. Smaller values indicate more accurate probabilities.

| Forecast | Brier score |
| --- | ---: |
| Quoted midpoint | 0.129887 |
| Baseline | 0.130351 |
| Expanded | 0.130477 |
| Expanded with interactions | 0.130551 |

The [midpoint comparison](studies/other-hypotheses.md#forecast-quality) had the lowest observed error. The [paired test](notes/paired-inference.md) asked a narrower question. Did the expanded model improve on the baseline? The baseline score minus the expanded score was −0.000126. A 95% interval from resampling blocks of dates ran from −0.000381 to +0.000110. That interval applies to the two models. It tells us nothing directly about the significance of the midpoint's lead.

An overall score can hide costly errors in a small subset of contracts. [Favorite](studies/favorite.md) examines one such subset. Even a well-calibrated midpoint might be unavailable to a buyer. [Jump](studies/jump.md) examines how the available prices changed.

## Does the forecast target change the answer?

The [multi-horizon study](studies/volatility-horizons.md) compares future realized variance with the size of the remaining move to the closing average. The [implied volatility study](studies/implied-volatility.md) asks what the current quote identifies. The [calibration study](studies/settlement-calibration.md) scores forecasts against official payouts.

The 4,999-contract test above uses one observation per contract. The calibration study uses several observation times, including earlier points when more uncertainty remains. Compare Brier scores within each common panel. The difference in score levels across panels cannot tell us which model improved.

## Reconstructing the order book

The 60-day Kalshi study covered **5,696 Bitcoin markets**, **3.48 billion level-2 order book rows**, and **243 million trade records**. Reconstructing the book at one-second intervals produced 5,126,400 observations.

To check reconstruction accuracy, we compared the optimized replay with a decimal-arithmetic reference implementation. The two matched on **all 900 observations in the reference sample**. The broader audit flagged inconsistent updates in 52 markets. Without sequence numbers, the study could not establish that every event was captured. [Replay audit](notes/order-book-replay.md)

## Why a small aggregate discrepancy matters

Recorded volume fell just **0.213%** short of the official total in the initial sample. Checking each market separately revealed a much larger reconciliation problem.

| Sample (UTC) | Markets with an exact volume match | Match rate |
| --- | ---: | ---: |
| Oct 2 – Nov 30, 2026 | 1,321 of 5,696 | 23.2% |
| Dec 4–10, 2026 | 664 of 664 | 100% |

In the second sample, 2,018 files passed schema and basic value checks, and no duplicate trade IDs appeared across files. The later sample reconciled cleanly. The earlier discrepancy remains unresolved. [Market-level audit](notes/volume-reconciliation.md)

## What disappears from a spread estimate?

Of the 399,751 observations excluded from the spread calculation, **332,154 had an empty side of the book**. That accounts for 83.1% of exclusions. A market can become one-sided as the outcome becomes clearer, so treating every exclusion as a data error would obscure part of the liquidity story.

Each 15-minute market in the initial sample contributes 900 one-second observations. Coverage counts every second in the denominator. The median spread includes only seconds with a consistent, uncrossed, two-sided quote that passed freshness checks.

| Period | Seconds with valid quotes | Total seconds | Valid two-sided quote coverage | Median spread when measurable |
| --- | ---: | ---: | ---: | ---: |
| First 14 minutes | 4,635,215 | 4,784,640 | 96.9% | 1.0¢ |
| Final minute | 91,434 | 341,760 | 26.8% | 0.1¢ |

Coverage fell by **70.1 percentage points**. In the final minute, the median spread described just **16 seconds per market on average**. A narrower quoted spread alone cannot establish lower trading costs. [Coverage study](notes/quote-coverage.md) · [One-page chart](pdf/quote-coverage.pdf)

## Checks readers can repeat

- **Observation count** — 5,696 markets × 900 seconds = 5,126,400 observations.
- **Excluded observations** — 5,126,400 total − 4,726,649 valid = 399,751 excluded.
- **Share of exclusions with an empty side** — 332,154 ÷ 399,751 = 83.1%.
- **Final-minute coverage** — 91,434 valid seconds ÷ 341,760 total seconds = 26.8%.
- **Average seconds with valid quotes in the final minute** — 91,434 ÷ 5,696 ≈ 16.05 seconds.

## Data and limits

The Kalshi liquidity study uses exchange market metadata and historical KACData order books and trades. The liquidity aggregates describe displayed prices and sizes. They cannot establish fill probability, execution costs or trading profits.

Readers can check the calculations above from the reported aggregates. Independently reproducing the full analysis would require the underlying data and research software.
