[Research notes](../README.md#research-notes) · Data engineering and reconciliation

# Does a missing trade record mean no trading occurred?

**A market can appear in the book data and disappear from an activity feed.** The August 14–21, 2026 Polymarket audit treated missing channel coverage separately from measured inactivity.

## Compare coverage by market

The sample consists of 2,304 five-minute markets grouped by opening date in UTC. Each channel was matched to the same market list. The row totals below describe the original channels, which record different kinds of observations.

| PMData channel | Recorded rows | Markets with records | Markets without records |
| --- | ---: | ---: | ---: |
| Order book events | 281,570,041 | 2,304 | 0 |
| Trade messages | 3,990,790 | 2,270 | 34 |
| On-chain events | 12,495,790 | 2,274 | 30 |

Without a market-level overlap table, the number missing **at least one** activity feed is bounded by 34 and 64. The lower bound assumes that the smaller missing set falls entirely inside the larger one. The upper bound assumes that they are disjoint. Adding the two counts as if they were unique markets would assume the latter without evidence.

## Check outcomes separately

After [matching official market outcomes](outcome-labels.md), a second check compared outcomes reconstructed from historical reference reports with official records. Of 2,304 comparisons, 2,302 agreed and two remained unresolved. Those discrepancies concern the reconstruction. The PMData source labels that were already populated all agreed with the official outcomes.

## Consequence for analysis

A missing message stream leaves activity unknown. Multiple on-chain events may also describe related parts of an economic transaction. Counting rows as independent trades or filling every missing count with zero would impose assumptions the coverage audit cannot verify.

---

Source data include [PMData](https://pmdata.dev) · [BTC order book dataset](https://huggingface.co/datasets/mileswangs/polymarket-btc-updown-5m-orderbook-tick-data) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Analysis and aggregate tables by the author. Official market records via [Polymarket](https://docs.polymarket.com/market-data/discover-markets).

[All notes](../README.md#research-notes) · [Next → Can a historical record contain a value from the future?](timestamp-audit.md)
