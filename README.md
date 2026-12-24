# Quote availability in Bitcoin prediction markets

**Did tighter spreads near expiry mean better liquidity?** In 5,696 Kalshi 15-minute BTC markets, the median quoted spread narrowed from 1.0¢ to 0.1¢ in the final minute. Yet a valid bid and ask were present for only **16 of those 60 seconds on average**.

[Read the one-page research note (PDF)](pdf/quote-coverage.pdf)

## What changed near expiry

The sample covers 60 days from October 2 through November 30, 2026 (UTC). Each market contributes 900 one-second observations. The table gives equal weight to each second within a period.

| Time in the market | Seconds with valid quotes | Total seconds | Coverage | Median spread when valid |
| --- | ---: | ---: | ---: | ---: |
| First 14 minutes | 4,635,215 | 4,784,640 | 96.9% | 1.0¢ |
| Final minute | 91,434 | 341,760 | 26.8% | 0.1¢ |

Coverage fell by **70.1 percentage points**. Its denominator includes every second in each period. The median spread includes only seconds with a consistent, uncrossed, two-sided quote that passed freshness checks. In the final minute, 73.2% of seconds fell outside that calculation.

## Why the distinction matters

A market can become one-sided as the outcome becomes clearer. When one side disappears, the spread becomes undefined. The tighter spreads we can still observe tell us little about trading costs during the rest of the minute. Reporting coverage alongside the spread makes this change in the sample visible.

## Data and limits

The study uses Kalshi market metadata and historical KACData order books and trades. Recorded trade quantity was 0.213% below official volume over the sample. The cause remains unresolved. The study excluded inconsistent quotes from spread estimates.

These historical aggregates describe displayed prices. They cannot establish fill probability, execution costs or trading profits.
