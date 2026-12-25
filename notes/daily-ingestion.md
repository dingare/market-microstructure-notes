[Research notes](../README.md#research-notes) · Data engineering and reconciliation

# Can a daily data pipeline pass checks and still have missing timestamps?

**An exact volume match can coexist with timestamp gaps.** The December 20, 2026 UTC Kalshi refresh illustrates why a daily quality report needs separate checks for coverage, content, time and storage.

## Account for the day

The official catalog and the historical data catalog both covered 96 quarter-hour markets. The daily audit counted 192 opening-day files and 96 supplementary files.

| Data layer | Files | Records |
| --- | ---: | ---: |
| Level-2 order books | 192 | 64,407,245 |
| Recorded trades | 96 | 5,234,868 |

All primary files passed schema and identity checks. Recorded volume matched official volume in every market. Across the relevant record partitions, the audit found no missing or duplicate trade IDs.

## Two exceptions worth keeping visible

**Timestamps.** Every record had a receipt time, but 534 order book snapshots lacked an exchange time. Substituting one clock for the other would make the data look cleaner while changing what a time comparison means.

**File requests.** Of 232 requests for dates outside the market opening day, 136 returned a missing-file response. The audit tracked these separately from required opening-day files. Simply dividing failed requests by all requests would obscure whether a required market was actually missing.

## Check the stored result and repeat the job

An independent read verified byte lengths and checksums for 318 distinct entries totaling 665,993,597 bytes. The entry count includes supporting material as well as market data. A repeat of both ingestion stages recognized completed work. Six ingestion regression tests passed in the recorded run.

The storage checks establish that the saved bytes could be retrieved intact. [Replay consistency](order-book-replay.md) and [reference series continuity](reference-continuity.md) require their own tests.

---

Sources include historical Kalshi market records and KACData order book and trade archives. Reference data from BRTI.

[All notes](../README.md#research-notes) · [Next → How many hours are in seven daily downloads?](reference-continuity.md)
