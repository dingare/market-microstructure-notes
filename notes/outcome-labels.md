[Research notes](../README.md#research-notes) · Data engineering and reconciliation

# What if the final quote gives the wrong outcome?

**Missing labels and incorrect labels require different checks.** The historical Polymarket audit found both after matching two third-party datasets against the official market catalog.

## Keep both versions

The study looked up the official result for each market and kept the source label separately. Keeping both labels made it possible to distinguish an absent label from a populated label that disagreed with the official outcome. The two datasets cover separate periods in 2026, with a gap between them.

| Source | Markets | Official outcomes found | Missing source labels | Populated labels that disagreed |
| --- | ---: | ---: | ---: | ---: |
| Kacho, March–May | 15,682 | 15,682 | 1,456 | 24 |
| PMData, August | 2,304 | 2,304 | 39 | 0 |
| **Total** | **17,986** | **17,986** | **1,495** | **24** |

Missing labels affected 8.31% of the combined sample. Those rows could be recovered by matching official records. A check limited to null values would still have missed 24 disagreements.

## Use the correct denominator

The first source inferred outcomes from the last quote. Of its 15,682 markets, 14,226 had a populated label. The disagreement rate among those labels was 24 / 14,226, about 0.17%. That rate answers a different question from the share of all markets lacking a label.

Verified outcomes belong on the evaluation side of a historical study. The study kept verified outcomes separate from information observed during the market so the answer could not become an input. The periods also used different settlement conventions, so a complete outcome table alone does not make them interchangeable.

[Independent checks across data channels](feed-coverage.md)

---

[Kacho historical markets](https://huggingface.co/datasets/kachoio/polymarket-5-minute-crypto-up-down-markets) · CC0. Source data include [PMData](https://pmdata.dev) · [BTC order book dataset](https://huggingface.co/datasets/mileswangs/polymarket-btc-updown-5m-orderbook-tick-data) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Analysis and aggregate tables by the author. Official market records via [Polymarket](https://docs.polymarket.com/market-data/discover-markets).

[All notes](../README.md#research-notes) · [Next → Does a missing trade record mean no trading occurred?](feed-coverage.md)
