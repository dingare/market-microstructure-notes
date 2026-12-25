# Prediction Market Microstructure & Data Engineering

How much can we infer about liquidity from the quotes we actually observe? This project examines three sources of uncertainty in historical market research: incomplete records, changes in quote availability, and results that fail to generalize.

[Read the one-page study on quote coverage (PDF)](pdf/quote-coverage.pdf)

**Start here** · [Can a forecast improvement survive a statistical test?](notes/paired-inference.md) · [What did 4,375 mismatches reveal?](notes/volume-reconciliation.md) · [How reliable were the outcome labels?](notes/outcome-labels.md)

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

To check reconstruction accuracy, I compared the optimized replay with a decimal-arithmetic reference implementation. The two matched on **all 900 observations in the reference sample**. The broader audit flagged inconsistent updates in 52 markets. Without sequence numbers, the study could not establish that every event was captured.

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

In a separate Polymarket study, I froze the research specification before evaluating two validation days and two final test days. A positive training result turned negative in both periods. The specification stayed unchanged between evaluations.

The four held-out days provided insufficient evidence for a durable effect. Any revision informed by those results would require fresh evaluation data.

### Checks readers can repeat

- **Observation count** — 5,696 markets × 900 seconds = 5,126,400 observations.
- **Excluded observations** — 5,126,400 total − 4,726,649 valid = 399,751 excluded.
- **Share of exclusions with an empty side** — 332,154 ÷ 399,751 = 83.1%.
- **Final-minute coverage** — 91,434 valid seconds ÷ 341,760 total seconds = 26.8%.
- **Average seconds with valid quotes in the final minute** — 91,434 ÷ 5,696 ≈ 16.05 seconds.

### Data and limits

The Kalshi study uses exchange market metadata and historical KACData order books and trades. These historical aggregates describe displayed prices. They cannot establish fill probability, execution costs or trading profits.

Readers can check the calculations above from the reported aggregates. Independently reproducing the full analysis would require the underlying data and research software.
