# Can a Bitcoin forecast become a trading strategy?

**Quantitative research on Kalshi and Polymarket · Binary options, market microstructure and historical simulation**

Bitcoin jumps. A prediction market moves in the same direction. Could a trader have earned anything from that move by the time the quote was available? Now consider the opposite situation. One outcome looks almost certain. How often can the market be wrong before a long string of small wins disappears?

These questions became **Jump** and **Favorite**, two studies of Kalshi's 15-minute Bitcoin contracts. We started with the payoff of a digital option, compared probability forecasts with market quotes and replayed the order book to see what a trader could have paid. **In historical simulations, Jump struggled to capture the move. Favorite struggled to absorb rare losses.**

## Research map

| Research direction | Depth of evidence | Main finding |
| --- | --- | --- |
| **[Jump](studies/jump.md)** · Can a BTC shock be traded? | Fixed specification, four new days | Most quotes had already moved. Seven simulated fills in the later test produced a net loss. |
| **[Favorite](studies/favorite.md)** · Is the likely outcome underpriced? | Fixed specification, four new days | 229 of 233 simulated positions won. One more loss would have erased the gain. |
| [Protection and reversals](studies/validation.md#what-the-next-six-days-tested) | Later six-day comparison | Exiting reduced losses in one comparison. The full portfolio still lost money. |
| [Digital-option forecasts](studies/other-hypotheses.md#forecast-quality) | Rolling forecasts and paired inference | Extra complexity failed to beat a simple market benchmark. |
| [Opening behavior](studies/other-hypotheses.md#opening-behavior) | Timing and selection stress tests | A promising result was sensitive to when the market was sampled. |
| [Order book and relative value](studies/other-hypotheses.md#order-book-and-relative-value) | Historical replay | Four apparent two-contract opportunities yielded no complete pair at the observed terms. |
| [Polymarket continuation](studies/polymarket.md) | Separate validation and final test | Both later periods reversed the positive training result. |
| [Polymarket alternatives](studies/polymarket.md#other-experiments) | Training sensitivity studies | A 32-scenario study and a separate 40-scenario study found no positive case. |
| [Liquidity and data engineering](#research-overview) | Full-sample audit and reference checks | 5.1 million book states reconstructed. Only 26.8% of final-minute seconds had valid two-sided quotes. |
| [Independent venue confirmation](notes/evidence-limits.md) | Designed, blocked by coverage | No verified overlapping observations. The question remains open. |

Depth describes the strongest check completed in each direction. A test on new dates applies only to the specification frozen for that test. Most later variations share historical data.

[Compare Jump and Favorite](studies/validation.md) · [Experiment register](#experiment-register) · [18 research notes](#research-notes) · [Liquidity study (PDF)](pdf/quote-coverage.pdf)

## 1. Why move from Polymarket to Kalshi?

The project began with [five-minute Bitcoin markets on Polymarket](studies/polymarket.md). Several experiments found small directional patterns in historical quotes. Once we accounted for spreads, fees and missing observations, the conclusions often changed. That raised a more basic question. Could we reconstruct what the market actually offered at each point in time?

We chose Kalshi, a major US prediction market exchange, for the next stage. We expected more usable liquidity and wanted a longer, more consistent record of quotes, trades and official settlement outcomes. Three features made its Bitcoin series a good fit for systematic research.

| Requirement | Evidence from the study | Why it mattered |
| --- | --- | --- |
| Observable liquidity | Across 5,696 markets, median official volume was 3.37 million contracts per market. When two-sided quotes were valid, the median spread was 1.0¢ and the median size on the thinner side at the best quote was 2,078 contracts. | We could compare a forecast with the prices and sizes displayed in the historical record. [Depth study](notes/displayed-depth.md) |
| Data coverage and consistency | The initial 60 days contained 3.48 billion order book rows and 243 million trade records. The reference audit matched all 11,392 opening and closing values. | Repeated contracts made it possible to compare results across dates and reconcile outcomes. [Data checks](notes/reference-continuity.md) |
| A market suited to automation | Standardized contracts repeat through the day. Kalshi provides [programmatic market access](https://docs.kalshi.com/welcome) and [streaming order book updates](https://docs.kalshi.com/websockets/orderbook-updates). | A research system can observe many markets consistently, record missing quotes and test whether a result survives delay. |

The samples cover different dates, durations and settlement conventions. They support a choice of research dataset. A venue-wide liquidity ranking would require comparable contracts observed at the same time. Even on Kalshi, valid two-sided quotes were present in only **26.8% of final-minute seconds**.

## 2. Start with the payoff

A YES contract in the series studied paid **one dollar** if the closing BTC reference was at least the opening target and **zero** otherwise. NO paid the complement. Economically, YES behaves like a cash-or-nothing digital call. A large win in BTC and a narrow win pay the same dollar.

The contract settles against an average. A last-tick BTC chart alone cannot tell you what it is worth. We worked through three questions.

1. **Where is BTC relative to the target?** The same price change can have a large effect on the chance of crossing a nearby target and very little effect far from it.
2. **How much uncertainty remains?** Time and volatility affect how much the final reference can still move. During the averaging period, some observations are already fixed. The rest remain uncertain.
3. **Does the estimate improve on the market?** We compared probabilities with official outcomes on the same contracts and used the quote midpoint as a benchmark. A more complex forecast can lose to that simple benchmark. [Forecast comparisons](notes/forecast-comparison.md)

**Pricing and forecasting answer different questions.** A textbook digital option is worth the discounted expected payout under a risk-neutral distribution. For our forecasting test, we wanted the real-world chance of settlement. With a one-dollar payout, that probability also gives the expected cash payoff in dollars. The market midpoint was a useful forecast benchmark, but nobody was guaranteed a trade there.

**The strategy test starts at the available price.** We asked whether the expected payout could cover the price a buyer would face and the fees, then checked the result against outcomes. Quotes could change or disappear before an order arrived. A rare reversal could erase many small gains. Those two failure modes motivated different experiments.

## 3. From a forecast to a strategy test

| Question | Jump | Favorite |
| --- | --- | --- |
| What is the starting hypothesis? | The market may adjust too slowly or overshoot after a shock. | The market may assign too much probability to rare reversals. |
| What is the simplest competing explanation? | The observed move happened before anyone could transact at the earlier quote. | Frequent wins are already reflected in a high purchase cost. |
| What could overturn the thesis? | The largest moves disappear from the attainable sample, or the result reverses on new dates. | A few unexpected losses consume the margin, or protection sacrifices too many winners. |
| What did we conclude? | The reaction is measurable. Profitability remains unconfirmed. | Tail risk dominates the decision. The positive result was fragile. |

All strategy results are **historical simulations**. The studies distinguish exploration, tests fixed before scoring and follow-up analysis on reused dates. No study here establishes live profitability.

## Experiment register

The four registers contain **88 comparisons and diagnostics** across Jump (25), Favorite (27), other Kalshi hypotheses (20) and Polymarket (16). Several rows summarize related variants. Many reuse the same observations, so the total describes research coverage. It cannot be treated as a count of independent trials.

| Research question | Where to look |
| --- | --- |
| How quickly did quotes change, and did a jump leave anything to capture? | [Jump experiments](studies/jump-tests.md) |
| Did higher accuracy, better fills or protection improve the full result? | [Favorite experiments](studies/favorite-tests.md) |
| Did either idea hold up on previously unused dates? | [Shared validation and later risk tests](studies/validation.md) |
| What else did we try on Kalshi? | [Opening behavior, forecast extensions, cross-market and book studies](studies/other-hypotheses.md) |
| What carried over from the earlier venue? | [Polymarket experiments and rejected hypotheses](studies/polymarket.md) |
| What work supports these conclusions? | [Research notes](#research-notes) · [Data and arithmetic checks](#research-overview) |

The public studies report aggregate evidence and limitations. They omit the working models, signal definitions, selected settings and order logic. A reader can check the published arithmetic without reconstructing a trading system.

## Research notes

These 18 notes cover Kalshi and Polymarket studies. Each note describes a question, the evidence and the limits of the conclusion. Several notes examine the same sample from different angles. Counts across studies overlap.

### Forecast evaluation and statistical inference

| Research note | Main finding |
| --- | --- |
| [Did more information improve the forecast?](notes/forecast-comparison.md) | A paired comparison on 4,999 contracts found no consistent reduction in forecast error. |
| [Could one unusual day explain the result?](notes/paired-inference.md) | Leaving out each date preserved the sign of the estimate, but the confidence interval included zero. |
| [How often did a 95% interval contain the outcome?](notes/interval-coverage.md) | Nominal 95% intervals covered the outcome in 77.94% of 3,405 forecasts. All four days fell short. |
| [How much does searching change the evidence?](notes/search-selection.md) | One candidate reached the benchmark in 3.23% of resamples. Allowing any of 16 to reach it raised that figure to 47.26%. |
| [Did the ranking hold up on later dates?](notes/rank-stability.md) | Across 541 alternatives, the rank correlation between consecutive historical periods was −0.049. |

### Liquidity and market microstructure

| Research note | Main finding |
| --- | --- |
| [Which seconds disappear from a spread estimate?](notes/quote-coverage.md) | The final minute represented 6.7% of observations and 62.6% of the seconds excluded from spread estimates. |
| [How much size sat behind the tighter spread?](notes/displayed-depth.md) | Near expiry, typical size at the best quote fell 89.3% even as depth across nearby levels rose 17.1%. |
| [Were the busiest hours also the deepest?](notes/volume-and-depth.md) | Among four documented hourly groups, the group with the most turnover had 31.2% less typical depth than the deepest group. |
| [What would establish that one market led another?](notes/evidence-limits.md) | An independent cross-venue check had no verified overlap. Reporting 0% agreement would have been misleading. |

### Data engineering and reconciliation

| Research note | Main finding |
| --- | --- |
| [What does a perfect replay check actually prove?](notes/order-book-replay.md) | The optimized and reference reconstructions agreed at 900 of 900 sampled points. The full audit still found inconsistencies in 52 markets. |
| [How can a 0.213% gap coexist with thousands of discrepancies?](notes/volume-reconciliation.md) | Only 1,321 of 5,696 markets matched official volume exactly. A separate 664-market sample matched throughout. |
| [Can a daily data pipeline pass checks and still have missing timestamps?](notes/daily-ingestion.md) | A 96-market refresh reconciled every market and passed six regression tests. Exchange times were absent on 534 snapshots. |
| [How many hours are in seven daily downloads?](notes/reference-continuity.md) | Seven overlapping daily extracts contained 175 hourly references but only 169 unique hours. |
| [What if the final quote gives the wrong outcome?](notes/outcome-labels.md) | Official records filled 1,495 missing labels and identified 24 disagreements across 17,986 markets. |
| [Does a missing trade record mean no trading occurred?](notes/feed-coverage.md) | An eight-day sample had order books for all 2,304 markets. The two activity feeds covered different counts. |

### Research audits and validation

| Research note | Main finding |
| --- | --- |
| [Can a historical record contain a value from the future?](notes/timestamp-audit.md) | A review of 22 public source files found two ways a completed observation could appear too early. |
| [How many independent tests are in 32 scenarios?](notes/scenario-dependence.md) | All 32 corrected scenarios were negative. They shared the same four training days. |
| [What happened on held-out dates?](notes/holdout-evaluation.md) | A fixed historical specification moved from a positive training result to negative results in both later samples. |

## Research overview

### 1. Reconstructing the order book

The 60-day Kalshi study covered **5,696 Bitcoin markets**, **3.48 billion level-2 order book rows**, and **243 million trade records**. Reconstructing the book at one-second intervals produced 5,126,400 observations.

To check reconstruction accuracy, we compared the optimized replay with a decimal-arithmetic reference implementation. The two matched on **all 900 observations in the reference sample**. The broader audit flagged inconsistent updates in 52 markets. Without sequence numbers, the study could not establish that every event was captured.

### 2. Why a small aggregate discrepancy matters

Recorded volume fell just **0.213%** short of the official total in the initial sample. Checking each market separately revealed a much larger reconciliation problem.

| Sample (UTC) | Markets with an exact volume match | Match rate |
| --- | ---: | ---: |
| Oct 2 – Nov 30, 2026 | 1,321 of 5,696 | 23.2% |
| Dec 4–10, 2026 | 664 of 664 | 100% |

In the second sample, 2,018 files passed schema and basic value checks, and no duplicate trade IDs appeared across files. The later sample reconciled cleanly. The earlier discrepancy remains unresolved.

### 3. What disappears from a spread estimate?

Of the 399,751 observations excluded from the spread calculation, **332,154 had an empty side of the book**. That accounts for 83.1% of exclusions. A market can become one-sided as the outcome becomes clearer, so treating every exclusion as a data error would obscure part of the liquidity story.

Each 15-minute market in the initial sample contributes 900 one-second observations. Coverage counts every second in the denominator. The median spread includes only seconds with a consistent, uncrossed, two-sided quote that passed freshness checks.

| Period | Seconds with valid quotes | Total seconds | Valid two-sided quote coverage | Median spread when measurable |
| --- | ---: | ---: | ---: | ---: |
| First 14 minutes | 4,635,215 | 4,784,640 | 96.9% | 1.0¢ |
| Final minute | 91,434 | 341,760 | 26.8% | 0.1¢ |

Coverage fell by **70.1 percentage points**. In the final minute, the median spread described just **16 seconds per market on average**. A narrower quoted spread alone cannot establish lower trading costs.

### 4. Testing whether a result generalizes

In a separate Polymarket study, we froze the research specification before evaluating two validation days and two final test days. A positive training result turned negative in both periods. The specification stayed unchanged between evaluations.

The four held-out days provided insufficient evidence for a durable effect. Any revision informed by those results would require fresh evaluation data.

### Checks readers can repeat

- **Observation count** — 5,696 markets × 900 seconds = 5,126,400 observations.
- **Excluded observations** — 5,126,400 total − 4,726,649 valid = 399,751 excluded.
- **Share of exclusions with an empty side** — 332,154 ÷ 399,751 = 83.1%.
- **Final-minute coverage** — 91,434 valid seconds ÷ 341,760 total seconds = 26.8%.
- **Average seconds with valid quotes in the final minute** — 91,434 ÷ 5,696 ≈ 16.05 seconds.

### Data and limits

The Kalshi liquidity study uses exchange market metadata and historical KACData order books and trades. The liquidity aggregates describe displayed prices and sizes. They cannot establish fill probability, execution costs or trading profits.

Readers can check the calculations above from the reported aggregates. Independently reproducing the full analysis would require the underlying data and research software.
