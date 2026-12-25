[Research notes](../README.md#research-notes) · Data engineering and reconciliation

# What does a perfect replay check actually prove?

**Two implementations can agree on the same imperfect input.** A comparison against a reference calculation and an audit of the source records address different causes of error.

## The scale and the control

The 60-day Kalshi study covered 3,484,906,758 level-2 source rows and 243,009,907 recorded trade events. The research panel had one observation per second, giving 5,696 × 900 = 5,126,400 states.

The compiled reconstruction matched a decimal-arithmetic reference at all 900 sampled states. Separate checks covered information ordering and recovery after a replacement snapshot. The agreement supports the implementation on that sample. It does not validate every input across all 5.1 million states.

## Inspect the full source

| Diagnostic | Recorded count | Interpretation |
| --- | ---: | --- |
| Updates implying a negative quantity at a level | 1,534 | The reconstructed state became inconsistent. |
| Markets with those updates | 52 | Multiple incidents can affect one market. |
| Receive timestamps moving backward | 3,378 | The recording clock can disagree with file order. |
| Exchange timestamps moving backward | 4 | A second clock also showed reversals. |

The study flagged inconsistent states until a replacement snapshot established a new book. This affected 40,442 one-second observations. An update count and an affected-second count measure different things. A single inconsistent update can affect many observations.

## What remains unknown

No sequence numbers were available to prove uninterrupted event capture. A complete file inventory and a successful reference comparison can coexist with omissions within a file. The [market-by-market reconciliation](volume-reconciliation.md) supplies an independent check using official volume totals.

---

Sources include historical Kalshi market records and KACData order book and trade archives.

[All notes](../README.md#research-notes) · [Next → How can a 0.213% gap coexist with thousands of discrepancies?](volume-reconciliation.md)
