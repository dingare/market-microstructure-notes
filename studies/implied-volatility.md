# How much volatility was in the quote?

[Kalshi research](../README.md#kalshi-research) · [Recent volatility](volatility-horizons.md) · [Next study · Independent checks](path-and-strike.md)

**The typical ratio of implied to trailing hourly realized volatility was 1.033 at scheduled observations.** In a separate test the pre-shock implied estimate produced larger repricing errors than a simple historical measure. I wanted to understand why an estimate that explained the current quote could fail so quickly.

## Can one digital price identify volatility?

Realized volatility (RV) summarizes past BTC movements. Implied volatility (IV) is the volatility that would reconcile a model with a quoted price. With a binary payout, the same price can have two solutions. For example, when BTC is below the target, more dispersion can initially help YES. At very high volatility the probability can turn back down in a lognormal model.

I checked the midpoint and the range of prices between bid and ask. I excluded ambiguous or imprecise cases without choosing the solution closest to historical RV.

| Scheduled observations across 5,032 contracts and 53 dates | Count |
| --- | ---: |
| Planned observations | 25,160 |
| Valid books | 24,120 |
| Also had usable underlying data | 18,559 |
| Sufficiently precise IV after range and spread checks | 16,521 |

Across the unrestricted positive volatility range, **9,458** of the 18,559 midpoints had two solutions, 8,812 had one and 289 had none. Restricting the range can leave one admissible solution where two existed originally. Final coverage was **89.0% of complete inputs and 65.7% of planned observations**.

## Measure the gap before trying to trade it

| Observation design | Usable estimates | Geometric mean of IV / hourly RV | Adjusted 99% interval |
| --- | ---: | ---: | ---: |
| Scheduled | 16,521 | 1.033 | 1.010–1.055 |
| Before selected BTC shocks | 30,687 | 1.103 | 1.078–1.129 |

At scheduled observations, annualized IV and RV had medians of 44.54% and 42.38%. I averaged paired log ratios before converting back to ratios. The intervals use blocks of dates. Dividing the two medians gives a different statistic. The second row uses later moves to select events. Its higher ratio cannot show that the market anticipated a shock.

## Test the next quote

**Conditional explanation.** On 30,146 comparable events, I supplied the observed BTC move and measured the absolute error in the predicted contract repricing. The mean was 1.634¢ with trailing RV and 1.933¢ with pre-event IV. The extra error was **0.299¢** per contract, with an adjusted 99% interval of +0.240¢ to +0.374¢. This comparison assumes knowledge of the BTC move.

**Forward prediction.** In a separate rolling exercise on 32 dates, the forecast had no access to the future underlying move. Over 9,942 observations, keeping the current midpoint gave a mean absolute error of 2.319¢ against 2.486¢ for the fitted forecast.

A useful diagnostic came from the observations nearest the strike. They accounted for 6.7% of the event pairs and 74.1% of the extra repricing error. Small spot errors can translate into large IV errors there. This breakdown came after scoring. It motivated a [check with neighboring contracts](path-and-strike.md) that could leave the target quote out entirely.
