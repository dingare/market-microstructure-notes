# Prediction Market Microstructure & Data Engineering

How much can we infer about liquidity from the quotes we actually observe? This project examines three sources of uncertainty in historical market research: incomplete records, changes in quote availability, and results that fail to generalize.

[Read the one-page study on quote coverage (PDF)](pdf/quote-coverage.pdf)

## 1. Reconstructing the order book

The 60-day Kalshi study covered **5,696 Bitcoin markets**, **3.48 billion level-2 order book rows**, and **243 million trade records**. Reconstructing the book at one-second intervals produced 5,126,400 observations.

To check reconstruction accuracy, I compared the optimized replay with a decimal-arithmetic reference implementation. The two matched on **all 900 observations in the reference sample**. The broader audit flagged inconsistent updates in 52 markets. Without sequence numbers, the study could not establish that every event was captured.

## 2. Why a small aggregate discrepancy matters

Recorded volume fell just **0.213%** short of the official total in the initial sample. Checking each market separately revealed a much larger reconciliation problem.

| Sample (UTC) | Markets with an exact volume match | Match rate |
| --- | ---: | ---: |
| Oct 2 – Nov 30, 2026 | 1,321 of 5,696 | 23.2% |
| Dec 4–10, 2026 | 664 of 664 | 100% |

In the second sample, 2,018 files passed schema and basic value checks, and no duplicate trade IDs appeared across files. The later sample reconciled cleanly. The earlier discrepancy remains unresolved.

## 3. What disappears from a spread estimate?

Of the 399,751 observations excluded from the spread calculation, **332,154 had an empty side of the book**. That accounts for 83.1% of exclusions. A market can become one-sided as the outcome becomes clearer, so treating every exclusion as a data error would obscure part of the liquidity story.

Each 15-minute market in the initial sample contributes 900 one-second observations. Coverage counts every second in the denominator. The median spread includes only seconds with a consistent, uncrossed, two-sided quote that passed freshness checks.

| Period | Seconds with valid quotes | Total seconds | Valid two-sided quote coverage | Median spread when measurable |
| --- | ---: | ---: | ---: | ---: |
| First 14 minutes | 4,635,215 | 4,784,640 | 96.9% | 1.0¢ |
| Final minute | 91,434 | 341,760 | 26.8% | 0.1¢ |

Coverage fell by **70.1 percentage points**. In the final minute, the median spread described just **16 seconds per market on average**. A narrower quoted spread alone cannot establish lower trading costs.

## 4. Testing whether a result generalizes

In a separate Polymarket study, I froze the research specification before evaluating two validation days and two final test days. A positive training result turned negative in both periods. The specification stayed unchanged between evaluations.

The four held-out days provided insufficient evidence for a durable effect. Any revision informed by those results would require fresh evaluation data.

## Checks readers can repeat

- **Observation count** — 5,696 markets × 900 seconds = 5,126,400 observations.
- **Excluded observations** — 5,126,400 total − 4,726,649 valid = 399,751 excluded.
- **Share of exclusions with an empty side** — 332,154 ÷ 399,751 = 83.1%.
- **Final-minute coverage** — 91,434 valid seconds ÷ 341,760 total seconds = 26.8%.
- **Average seconds with valid quotes in the final minute** — 91,434 ÷ 5,696 ≈ 16.05 seconds.

## Data and limits

The Kalshi study uses exchange market metadata and historical KACData order books and trades. These historical aggregates describe displayed prices. They cannot establish fill probability, execution costs or trading profits.

Readers can check the calculations above from the reported aggregates. Independently reproducing the full analysis would require the underlying data and research software.
