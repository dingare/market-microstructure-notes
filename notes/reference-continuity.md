[Research notes](../README.md#research-notes) · Data engineering and reconciliation

# How many hours are in seven daily downloads?

**A week of daily files can contain more than a week of observations.** The reference series in the Kalshi data audit included a preceding hour for each daily extract. The duplicated boundaries provided a consistency test.

## Count unique time before counting rows

The December 4–10, 2026 refresh produced seven daily sets, each covering 25 hours of the BTC reference series. Adjacent extracts shared one hour. At five observations per second, one complete hour contains 18,000 timestamps.

| Quantity | Calculation | Result |
| --- | --- | ---: |
| Hourly references across daily sets | 7 × 25 | 175 |
| Unique hours including the preceding hour | 175 − 6 | 169 |
| Unique timestamps across the extracts | 169 × 18,000 | 3,042,000 |
| New timestamps within the seven days | 168 × 18,000 | 3,024,000 |

All six overlapping hours matched on timestamp and value. Each hour contained the expected observation grid, with no duplicate or reversed timestamps within the hour. The first preceding hour explains the difference between unique coverage in the extracts and newly added coverage.

## A separate endpoint check

The earlier 60-day archive contained 1,441 hours including its initial preceding hour. Its 25,938,000 observations supported a check of both official endpoints for each of 5,696 markets. All 11,392 comparisons matched. The later 664-market batch likewise matched all 1,328 endpoints.

These tests answer different questions. Overlap checks compare independently downloaded copies of the same interval. Endpoint checks compare the reconstructed historical reference with official market records. Neither establishes when a historical observation first became available to a live observer.

[An example of a timestamp error](timestamp-audit.md)

---

Sources include Kalshi official market records and the CME CF Bitcoin Real Time Index (BRTI).

[All notes](../README.md#research-notes) · [Next → What if the final quote gives the wrong outcome?](outcome-labels.md)
