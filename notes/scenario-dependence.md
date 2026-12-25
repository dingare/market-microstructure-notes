[Research notes](../README.md#research-notes) · Research audits and validation

# How many independent tests are in 32 scenarios?

**Thirty-two negative results established sensitivity across a set of assumptions, while the calendar still contained just four days.** The distinction matters when counting evidence.

## Preserve the input population

The exploratory Polymarket study covered 1,151 markets. Duplicate removal reduced 1,667,676 recorded trade messages to 1,667,343. A total of 333 duplicate messages were removed, roughly 0.020% of the original count.

An earlier version of the simulation failed a correctness check. Its results were retained as invalid and excluded from the comparison. To separate the correction from a change in the underlying research population, the study compared the corresponding input files byte for byte. All 16 paired input sets matched.

## Separate implementation checks from empirical results

| Check | Finding | What it supports |
| --- | --- | --- |
| Input equivalence | 16 of 16 paired input sets matched | The correction can be examined against common inputs. |
| Corrected scenario comparison | 32 of 32 negative | No tested combination reversed the result on these dates. |
| Calendar coverage | Four training days | The scenarios share the same market environments. |
| Independent dates used for this study | None | The conclusion remains exploratory. |

The scenarios reused observations. Treating their signs as 32 independent coin tosses would give a misleadingly small probability. The fact that all were negative supports a much narrower decision. The tested variations supplied no positive case for advancing this version.

This sensitivity exercise and the [separate frozen evaluation](holdout-evaluation.md) address different hypotheses. Their results should stay separate.

---

Source data include [PMData](https://pmdata.dev) · [BTC order book dataset](https://huggingface.co/datasets/mileswangs/polymarket-btc-updown-5m-orderbook-tick-data) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Analysis and aggregate tables by the author. Official market records via [Polymarket](https://docs.polymarket.com/market-data/discover-markets).

[All notes](../README.md#research-notes) · [Next → What happened on held-out dates?](holdout-evaluation.md)
