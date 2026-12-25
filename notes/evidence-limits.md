[Research notes](../README.md#research-notes) · Liquidity and market microstructure

# What would establish that one market led another?

**The data could support a historical comparison of recorded events, but could not establish what a single observer would have seen first.** Two separate checks exposed different limitations.

## Event order and observation order

One retrospective timing study rechecked 173 order book files, 173 trade files and 43 dates of underlying market records. The audit covered 109,786,861 order book rows, 8,283,504 trade rows and 181,325,353 underlying market trade records.

Those counts establish scale. The timestamps still came from different systems. An event timestamp records when a source says something happened. A receipt timestamp records when a collector observed it. Without a shared observation clock, a measured gap can reflect both a market response and differences in transmission or recording delays.

## Coverage on a second venue

A related study sought independent observations from additional venues. The design separated three possible states.

| Observation status | Interpretation |
| --- | --- |
| Both feeds covered the interval and agreed | Agreement observed |
| Both feeds covered the interval and differed | Disagreement observed |
| One feed lacked verified coverage | Comparison unavailable |

Neither additional venue had verified coverage for the comparison set. The denominator for an independent agreement rate was therefore zero. Reporting 0% agreement would have turned a data limitation into a finding about markets.

## What would resolve it?

A stronger study would pair overlapping feeds with receipt timestamps recorded on a shared clock. It would report eligible overlap before calculating an agreement rate. The existing evidence leaves the independent comparison open.

[Why time labels can mislead](timestamp-audit.md) · [A channel coverage audit](feed-coverage.md)

---

Sources include Kalshi market records, KACData order books and trades, and historical Binance spot records.

[All notes](../README.md#research-notes) · [Next → What does a perfect replay check actually prove?](order-book-replay.md)
