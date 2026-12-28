# Continuation | How far did momentum carry?

[Research map](../README.md#research-map) · [Polymarket experiments](polymarket.md)

Sometimes I saw the quote take several steps in the same direction. I wondered whether I could join after the first move. [Work on order book events and the next price change](../references.md#continuation-and-the-next-price-change) suggested a sharper question. After paying the asking price, could I sell into enough further movement to cover a round trip?

## What might have persisted?

In a five-minute Bitcoin contract, new information might reach participants at different times. If quotes adjust in stages, an early move could help predict the next one. The prediction has to be large enough to cover the difference between buying and selling prices and the fees.

The first four comparisons on 1,151 training markets were negative after fees. A broader search over nine predefined candidates on the same dates found more encouraging results over longer horizons. A comparison covering both outcomes also looked promising. A modest increase in costs left little room for error.

Those variants shared market conditions. Three promising results from the same dates could all be consequences of the same unusually persistent price moves. We fixed one specification and carried it forward without intervening changes.

## What did a fixed test reveal?

| Period | Role | Result after costs |
| --- | --- | --- |
| Four training days | Explore and select | Positive for the chosen candidate |
| Two validation days | Score the fixed candidate | Negative on both days |
| Two final days | Score the same candidate again | Negative on both days |

Changing the idea after validation would have left two dates for a different question. Keeping it fixed meant all four days spoke to the original one. Some official outcomes had already been inspected for data quality. The separation concerns strategy selection.

## Trace the change

**Accounting.** The run recorded 132 passing unit tests. Checksums matched, and a separate calculation recovered the accounting totals and reconciled subgroup sums. These checks made a bookkeeping error a less compelling explanation. [Holdout audit](../notes/holdout-evaluation.md)

**Costs.** On the four held-out dates, fees accounted for **54.6% of the final loss** across 675 simulated positions. The other 45.4% was already lost at the simulated prices. Measured costs stayed similar to training. What changed was the direction of prices after entry. Replaying the same fills without fees still produced a loss.

**Market conditions.** The most active period had not produced the strongest training result. Time and market conditions overlapped, leaving too little evidence to attribute the reversal to a specific environment.

## What carried over to Kalshi?

**Research decision.** Keep the comparison of direction and costs in future studies. It showed exactly what changed between training and evaluation. This candidate lost on each of the four later days. A new sample would help distinguish a temporary market pattern from the effects of selecting a training winner.

The next research design needed separate evidence for what moved, what a buyer could obtain and what the contract eventually paid. Kalshi's repeated contracts and settlement records let us study all three. That distinction is central to [Jump](jump.md).

[Data sources and attribution](polymarket.md#why-use-another-venue-for-the-next-phase)
