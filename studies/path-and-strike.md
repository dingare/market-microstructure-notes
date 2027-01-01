# Can we check a price without using the quote itself?

[Kalshi research](../README.md#kalshi-research) · [Implied volatility](implied-volatility.md) · [Next study · Settlement probabilities](settlement-calibration.md)

A model can reproduce the price it was fitted to and still give a poor estimate of risk. I tested two sources of evidence outside the target quote. First I matched BTC paths that reached similar states by different routes. Then I hid one contract's order book and estimated its midpoint from two neighboring strikes.

## Does the route to the same price matter?

Consider a dip followed by a recovery and a rally followed by a retreat. Both can leave BTC the same distance from the target. If the first path tends to precede more turbulence, current spot alone misses something economically relevant.

I matched paths from the 2026 sample through Dec 14 using only observable characteristics, including volatility, excursion size, net return and distance to the strike. Matching used no subsequent moves. Of 2,629 pairs, 32 lacked complete follow-up, leaving **2,597 pairs**. The largest absolute standardized mean difference across the matching controls was 0.058.

| Subsequent outcome, in basis points | Dip first | Peak first | Paired difference and 95% interval |
| --- | ---: | ---: | ---: |
| Realized volatility over the remaining path | 11.543 | 11.318 | +0.225 [−0.020, +0.454] |
| Absolute move to the settlement average | 9.185 | 8.913 | +0.272 [−0.333, +0.897] |

Both estimates point toward larger moves after a dip. Both intervals include zero. The resampling kept the original pairs and varied blocks of dates. Residual differences between the matched paths could still explain the result.

## Can two neighboring strikes recover the middle one?

I reconstructed **288 order books for 96 expiries** on four dates. At each expiry the two hourly contracts and the 15-minute target shared a closing BTC average. I checked how the contracts treated equality at the strike before ordering their payouts. Only 1,634 of 2,400 scheduled observations had both usable neighbors and a target quote for scoring.

The higher strike's bid and lower strike's ask bound a range of prices consistent with the ordering of the payouts, assuming a common valuation within each spread. That range overlapped the target spread in **1,609 of 1,634 cases**. Its median width was 38¢ against a 1¢ median target spread. A wide range can be easy to satisfy.

| Estimate with the target book withheld | Mean absolute error | Median absolute error | Inside target spread |
| --- | ---: | ---: | ---: |
| Linear interpolation of probabilities | 3.362¢ | 2.344¢ | 10.7% |
| Interpolation on a normal quantile scale | **2.819¢** | 2.202¢ | 10.1% |
| BTC reference price and realized volatility | 2.948¢ | **2.187¢** | 9.8% |

Quantile interpolation improved the mean error over the BTC benchmark on two of four dates. The median slightly favored the BTC benchmark.

## Can the spread hide a change in volatility?

I used the neighboring bid and ask prices to estimate a range for the scale of the remaining BTC move. Across 1,175 paired observations from 95 expiries, only 73 pairs had ranges that no longer overlapped after allowing for time decay. These ranges reflect quote uncertainty under the model.

I then measured the error in explaining the change in the target midpoint. When both the center and scale of the distribution could adjust to the ending quotes, updating the scale reduced mean absolute error from 1.067¢ to 0.952¢. When I moved the center with observed BTC instead, the same update increased error from 1.008¢ to 1.225¢. Both comparisons use information from the end of the interval. Neither predicts the next move in advance.

**What the comparison buys us.** Neighboring strikes give a useful consistency check. Two quotes alone leave little room to distinguish a shift in the center of the distribution from a change in its shape. Withholding a contract at the same instant tests cross-sectional pricing. A forecast of tomorrow's payouts needs [a separate time-based test](settlement-calibration.md).
