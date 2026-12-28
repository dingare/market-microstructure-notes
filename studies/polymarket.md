[Research map](../README.md#research-map) · [Kalshi studies](other-hypotheses.md)

# Polymarket | Why a correct direction was not enough

The five-minute Bitcoin studies exposed two problems that shaped the later Kalshi work. A market can be predictable yet expensive to trade. An attractive result can also depend on which parts of the order book were actually recorded.

## A high hit rate with a negative result

In an early sample of 862 markets, 628 passed quote-quality checks. The remaining 234 consisted of 94 stale observations, 83 crossed or otherwise invalid observations and 57 missing a side. On the eligible markets, the favorite won **83.76%** of the time. The result after purchase costs and fees was negative.

Several overlapping subsets looked better. Choosing the strongest one after inspecting the table would overstate the evidence. The sample covered only about three days, and the snapshots could not establish how quickly an observer received a price.

This suggested a better question for [Favorite on Kalshi](favorite.md). What would happen to the margin if the rate of rare reversals were even slightly higher than anticipated?

## From a training winner to a failed test

| Stage | Comparison | What changed the decision? |
| --- | --- | --- |
| P01 · First screen | Four initial continuation variants across 1,151 training markets | All four were negative after fees, even where a comparison group did worse. |
| P02 · Broader search | Nine predefined candidates on the same training dates | Some looked promising over longer horizons. Several favorable variants shared much of their evidence. |
| P03 · Directional coverage | Expand the original comparison to both outcomes | Training remained positive. A modest increase in costs left little room for error. |
| P04 · Frozen evaluation | Two validation dates followed by two final test dates, unchanged | Both periods were negative. All four days were negative separately. |
| P05 · Diagnose the reversal | Separate the change in subsequent prices from the costs of participation | The directional advantage disappeared while measured costs stayed similar. Four dates could not establish the cause of the change. |
| P06 · Subgroup check | Compare time periods and different environments | The most active period was not the strongest training group. Time and market conditions were entangled. |

[Full chronology of the holdout](../notes/holdout-evaluation.md) · [How the source labels were verified](../notes/outcome-labels.md)

## Other experiments

| Test | Main observation | Research decision |
| --- | --- | --- |
| P07 · Early direction and alternative transaction assumptions | All 32 corrected scenarios were negative. The superseded run was excluded. | [Reject this version on training data](../notes/scenario-dependence.md) |
| P08 · Fixed versus adaptive objectives | All four primary comparisons were negative. Some participated in many fewer markets. | Smaller absolute losses could reflect less exposure. |
| P09 · Stricter screening | Selectivity reduced the sample but did not produce a positive main comparison. | No independent evidence for the restriction |
| P10 · A rebound after an extreme change | A small rebound was visible. The directional follow-up extended to both outcomes and remained negative after costs. | Keep the event study separate from the trading claim. |
| P11 · Forecast calibration | Nominal 95% intervals covered 77.94% of 3,405 forecasts. | [Uncertainty was understated](../notes/interval-coverage.md). |
| P12 · Disagreement between forecasts and quotes | A separate 40-scenario exercise was negative throughout. Its focal subgroup contained only seven distinct opportunities. | Too sparse to compare methods reliably |
| P13 · Additional confirmation | One variant still lost. The stricter alternative produced no eligible observations. | An empty sample has no measured performance. |
| P14 · Passive participation | Two quote-based scenarios offered no convincing improvement. The original data lacked the evidence needed to infer queue position. | Fill probability remained unknown. |
| P15 · Early exits on favorites | The tested combinations remained negative. In some cases the next available quote had moved sharply. | A planned loss limit did not bound the observed loss. |
| P16 · Audit of an external historical study | The review found two ways a completed observation could enter a record too early. | [Time-availability defect](../notes/timestamp-audit.md). Its financial effect was unmeasured. |

## Why use another venue for the next phase?

Different samples had different strengths. One set offered high-frequency snapshots, another a longer series of best quotes, and a third event-level records with separate activity feeds. Matching official records across two non-overlapping periods recovered 1,495 missing labels and identified 24 disagreements. Even the event-level dataset lacked trade messages for 34 of 2,304 markets.

The later Kalshi archive put the book, trades and official outcomes on a common 60-day calendar. That made it easier to diagnose failures at a consistent unit of observation. The Kalshi and Polymarket studies used different periods and contracts, so their results cannot identify a causal venue advantage.

**Data attribution.** The separate studies draw on PolyOrderbooks ([historical books](https://huggingface.co/datasets/polyorderbooks/polymarket-crypto-btc-5min-250ms-l2)), [Kacho historical markets](https://huggingface.co/datasets/kachoio/polymarket-5-minute-crypto-up-down-markets), [PMData](https://pmdata.dev) ([order book dataset](https://huggingface.co/datasets/mileswangs/polymarket-btc-updown-5m-orderbook-tick-data)) and Polymarket official outcomes. PolyOrderbooks and PMData report [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) terms. Tables summarize the historical analysis.

[Coverage across the feeds](../notes/feed-coverage.md) · [Back to the research map](../README.md#research-map)
