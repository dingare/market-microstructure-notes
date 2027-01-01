# Which kind of Bitcoin volatility matters for settlement?

[Kalshi research](../README.md#kalshi-research) · [Next study · Implied volatility](implied-volatility.md)

A sharp rally that reverses before the closing average can generate a lot of volatility and leave the payout unchanged. A smaller move that persists can decide the contract. **I found that the best way to improve a volatility forecast depended on which of these risks I asked it to measure.**

## Score two targets on identical paths

I used the CME CF Bitcoin Real Time Index (BRTI) to reconstruct scheduled quarter-hours, including intervals with no listed contract. The two targets use the same starting observation.

- **Movement to settlement** measures the squared log move to the final one-minute average. It is a second moment about zero, so predictable drift can contribute.
- **Future realized variance** sums squared one-second log returns through the end of the interval. Both legs of a round trip contribute even if the price returns to its starting point.

Across **236 scored dates from April through December 2026**, 21,419 of 24,768 scheduled quarter-hours passed common data and training checks. Incomplete paths removed 1,718 intervals and uneven historical coverage removed another 1,631. Six observations per path gave **128,514 forecasts per target and specification**. I refit each model using earlier dates only. All six observations share a closing average.

## Separate training history from recent information

A model estimated on more days can still respond to current conditions. I changed the length of the estimation history while keeping inputs fixed, then separately tested a shorter measure of recent variation with the original history.

![Longer estimation histories lowered settlement loss. A short-term input lowered future realized variance loss. Lines show paired 95% intervals.](figures/volatility-targets.svg)

The table reports 1,000 times the change in QLIKE, a loss that penalizes a variance forecast for being too large or too small relative to realized risk. **Negative values favor the change.** For a forecast variance *v* and realized target *Y*, I averaged *ln(v) + Y/v* over the same observations. The changes are in loss units. The brackets give individual 95% intervals from paired blocks of dates.

| Change from the same benchmark | Movement to settlement | Future realized variance |
| --- | ---: | ---: |
| Longer estimation history | −2.927 [−4.467, −1.382] | +0.005 [−0.428, +0.454] |
| Extend that history further | −4.771 [−8.261, −1.459] | +1.376 [+0.380, +2.341] |
| Add a short-term volatility measure | +0.228 [−1.151, +1.576] | −1.025 [−1.489, −0.597] |

Both longer histories reduced settlement loss in **eight of nine months**. Both gains survived a Holm correction for multiple comparisons in the planned tests. When I allowed for longer dependence across dates in a follow-up check, only the first gain retained that support. These comparisons share a benchmark and do not establish which longer history wins head to head.

## Where in the contract did the improvement occur?

I grouped the six observation times into consecutive pairs for display. Each time had the same number of paths. Each cell averages the two paired loss differences, with no refitting or selection of a winning time.

| Change and target | Early | Middle | Late, before averaging |
| --- | ---: | ---: | ---: |
| Longer history · settlement | −1.04 | −6.10 | −1.64 |
| Further extension · settlement | −1.86 | −11.05 | −1.40 |
| Short-term input · settlement | +0.39 | +0.77 | −0.48 |
| Short-term input · future variance | −0.47 | −0.83 | −1.78 |

The longer histories helped most in the middle of the contract. The short-term input improved the path variance forecast most near expiry. Across 35 comparisons within training windows, no short-term addition produced a statistically supported settlement improvement after adjustment for multiple comparisons.

**Research decision.** Carry the longer-history comparison into a fresh settlement test. The horizon breakdown is descriptive, the dates have been studied before, and this exercise ends before the averaging minute. It contains no strike or market price. The next question is whether a better estimate of risk improves [the probability of a payout](settlement-calibration.md).
