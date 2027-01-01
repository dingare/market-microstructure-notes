# Favorite | Can the likely winner be cheap?

[Research map](../README.md#research-map) · [27 comparisons](favorite-tests.md) · [Shared evaluation](validation.md)

Trading by hand, I kept seeing the favorite win. What stayed with me was how quickly one upset could undo those wins. The [public backtests of favorites](../references.md#favorite-and-the-cost-of-buying-certainty) gave me a starting comparison. **Was the market paying me enough to take the other side of a comeback?**

## 1. Why would an expensive contract offer value?

A small stake on an unlikely comeback can buy a large payoff. If buyers pay a premium for that possibility, they can leave the likely winner relatively cheap. That is the favorite-longshot hypothesis. An equally plausible explanation is that our forecast simply understates the true chance of a reversal. The two explanations make opposite predictions about the margin left after fees.

The payoff makes the distinction measurable. For equally sized one-dollar contracts held to settlement, the fraction of wins equals the average cash payout in dollars. From that payout subtract the average purchase price and fees. Paying more for greater certainty helps only if the increase in payouts covers the extra cost.

## 2. What did the simplest benchmark tell us?

In an earlier [Polymarket comparison](polymarket.md), the likely side won 83.76% of 628 eligible cases and still lost money after costs. The market had already charged buyers for much of the certainty they were buying.

We tested the same intuition on Kalshi. Over the initial 70 days, a broad price-only benchmark had a negative risk-adjusted result. A more selective candidate looked better under base costs but failed its original cost stress test. Revisiting dates where it looked good could generate a hypothesis. Those dates could no longer confirm it independently.

An audit of the original sample made the risk tangible. **One average loss consumed the gains from roughly 43 average correct outcomes**, including break-even outcomes in that average. Increasing accuracy by paying still more for each position could make that imbalance worse.

## 3. Audit the losses that should have been rare

In a selected historical cohort of 2,045 simulated purchases, both forecast and observed win rates exceeded 99%. The economics become clearer when we look at losses.

![Expected reversals of 6.97 and 19 observed reversals across 18 dates](figures/favorite-reversals.svg)

| Same 2,045 purchases | Forecast | Observed |
| --- | ---: | ---: |
| Share of wins | 99.66% | 99.07% |
| Share of reversals | 0.34% | 0.93% |
| Reversals | 6.97 expected | 19 realized |

The expected count sums the estimated loss probabilities. The rates divide each count by the same 2,045 purchases. A gap of **0.59 percentage points** in accuracy corresponds to about **2.7 times** the expected number of losses.

The 19 reversals occurred on 18 dates. A descriptive 95% block interval for the observed-to-expected ratio ran from 1.72 to 3.84. Selection, information timing and estimation error could all contribute. Applying the historical ratio to every future forecast would assume an explanation that this test never established.

## 4. Can a better price solve the problem?

We separated two benefits that can look identical in a summary of average purchase prices.

- **Price improvement.** On contracts acquired under both alternatives, did the buyer pay less?
- **Change in exposure.** Which purchases disappeared, and were those the ones that eventually lost?

On common contracts the lower price helped. In one selectivity test, however, a variant missed **444 purchases available to the control and retained all seven reversals** in that comparison. Lower participation offered little protection against the event we cared about most.

A separate prediction study asked what additional order book information helped us distinguish. AUC measures how often a randomly chosen positive case ranks above a negative one, counting ties as half. Chance ranking scores 0.5.

| Prediction task | Sample | Baseline AUC | Expanded AUC |
| --- | ---: | ---: | ---: |
| Obtaining a lower purchase price | 2,316 cases | 0.639 | 0.719 |
| Losing at settlement after a fill | 2,193 fills | 0.667 | 0.670 |

The gain in ranking was 0.080 for a better price and 0.003 for a loss. The second sample contained only 42 losses and the probability score deteriorated slightly. A useful forecast of purchase terms provided little evidence of better risk prediction.

## 5. How much of the gain survived on new dates?

On the four dates held back for the original comparison, 246 attempts produced 233 simulated purchases. We kept the purchases and costs fixed and asked what would happen if one winning settlement became a loss.

| Four-day comparison | Wins | Losses | Win rate | Result after fees |
| --- | ---: | ---: | ---: | --- |
| Historical simulation | 229 | 4 | 98.28% | Slightly positive |
| One additional reversal | 228 | 5 | 97.85% | Negative |

**Favorite finished ahead after fees.** For every 100 units of simulated gain before fees, about 45 went to fees and 55 remained. One more losing settlement would have consumed more than those 55 units. The second row is a sensitivity check on the same purchases. This four-day test is separate from the earlier calibration audit.

## 6. Would protection have paid for itself?

Testing a protective exit only on the positions that lost would give it the benefit of hindsight. The proper comparison starts with the same portfolio and counts the winners abandoned too early, the losses avoided and the positions where an exit was unavailable.

A [later six-day study](validation.md#what-the-next-six-days-tested) covered 568 contracts. One alternative reduced losses. Adding opposite exposure helped a little more in one comparison, but only six distinct contracts contributed to that increment across the timing assumptions. Every complete portfolio still lost money.

**Research decision.** Prioritize Favorite for a longer independent test. The positive four-day result gives us a precise question to answer. Does the margin survive enough reversals to cover both the losses and the winners given up by taking protective action?

[Settlement and tail calibration](settlement-calibration.md) · [Adverse selection](adverse-selection.md) · [Compare both strategies on the same dates](validation.md)
