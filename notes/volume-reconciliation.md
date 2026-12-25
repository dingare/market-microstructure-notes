[Research notes](../README.md#research-notes) · Data engineering and reconciliation

# How can a 0.213% gap coexist with thousands of discrepancies?

**Total volume looked close to the official figure. At the individual market level, fewer than one in four totals matched exactly.** Both statements describe the same 60-day Kalshi sample.

## Reconcile at two levels

For markets opening from October 2 through November 30, 2026 UTC, the recorded contract quantity and the official volume were summed separately. The units are contracts. They do not measure dollars invested or Bitcoin traded.

| Quantity | Contracts |
| --- | ---: |
| Official volume | 19,546,406,526.23 |
| Recorded quantity | 19,504,819,163.84 |
| Shortfall | 41,587,362.39 |

Dividing the shortfall by official volume gives 0.212762%. This measures the net difference over the sample. A separate check paired recorded and official quantities for each market and counted exact matches.

| Period in 2026 | Exact matches | Differences | Exact match rate |
| --- | ---: | ---: | ---: |
| Oct 2 – Nov 30 | 1,321 | 4,375 | 23.2% |
| Dec 4–10 | 664 | 0 | 100% |

The exact-match rate gives each market equal weight. It treats small and large mismatches identically. The aggregate calculation can hide many small differences and can also mask offsets between markets. These figures alone cannot distinguish the two explanations.

## Why the later result matters

In the December comparison, 2,018 files passed basic schema and identity checks. There were zero cross-file duplicate trade IDs and the totals agreed for every market. This establishes that exact reconciliation was possible in that sample.

The earlier discrepancy remains open. A stronger diagnosis would inspect the distribution of signed differences by market and date before attributing the gap to a particular source.

[Independent checks on the daily data pipeline](daily-ingestion.md)

---

Sources include historical Kalshi market records and KACData order book and trade archives.

[All notes](../README.md#research-notes) · [Next → Can a daily data pipeline pass checks and still have missing timestamps?](daily-ingestion.md)
