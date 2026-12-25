[Research notes](../README.md#research-notes) · Research audits and validation

# What happened on held-out dates?

**The training result did not carry over to either evaluation period.** This Polymarket experiment separated the question of generalization from the search for a better specification.

## Before evaluation

Several promising research variants had shared many of the same observations. Counting them as independent confirmations would exaggerate the evidence. The evaluation fixed one specification, recorded the plan and implementation version, and separated successive dates by their role.

The four evaluation days had been excluded from tuning. The data quality audit had already examined some official outcomes, so the holdout applies specifically to the decision under evaluation.

| Period | Role | Aggregate simulated result |
| --- | --- | --- |
| Four training days | Research and selection | Positive |
| Two validation days | Fixed evaluation | Negative |
| Two final test days | Same specification, unchanged | Negative |

All four evaluation days had a negative result individually. No changes were introduced between validation and the final test.

## Audit the run before interpreting it

The run recorded 132 passing unit tests. Saved input checksums were verified. A separate calculation reconstructed the accounting totals and checked subgroup sums against the aggregate. These checks support consistency of the recorded experiment. The sign reversal still matters even when the arithmetic checks out.

## Retire the sample

Four days are too few to separate selection effects from a change in market conditions. They are enough to show that a positive training result did not repeat here. A revised hypothesis informed by these outcomes now needs new dates.

A [separate sensitivity study](scenario-dependence.md) illustrates why trying more variants on the same dates cannot replace this step.

---

Source data include [PMData](https://pmdata.dev) · [BTC order book dataset](https://huggingface.co/datasets/mileswangs/polymarket-btc-updown-5m-orderbook-tick-data) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Analysis and aggregate tables by the author. Official market records via [Polymarket](https://docs.polymarket.com/market-data/discover-markets).

[All notes](../README.md#research-notes)
