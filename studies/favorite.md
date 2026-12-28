[Research map](../README.md#research-map) · [All Favorite tests](favorite-tests.md) · [Shared validation](validation.md)

# Favorite | How much is a high win rate worth?

**Finding.** The more likely outcome won 229 times in 233 simulated positions on four new dates. The small positive balance would have turned negative if just one additional outcome had gone against it.

## 1. Why study the expensive side?

A binary contract attracts two very different buyers. One accepts a small payoff on a likely outcome. The other pays little for a large payoff if the outcome reverses. If demand for a turnaround pushes the unlikely side too high, the favorite might offer value.

There is a competing explanation. The potential reversal may be more likely than a simple forecast suggests, particularly near a fast-moving settlement boundary. The favorite can then look safe precisely when its remaining reward leaves little room for error.

The economic question is whether the observed frequency of winning exceeds the cost of buying that set of contracts, including fees. A high hit rate by itself says very little.

## 2. Begin with the simplest control

In the initial 70-day Kalshi study, a broad price-only comparison produced a negative risk-adjusted result. A more selective version looked better at base costs, but failed the original cost stress test. Its attractive later-period result was examined after that rejection. Those dates were already part of the investigation.

An alternative that won more often also paid more for its wins. The higher hit rate did not consistently improve the net result. This redirected the investigation toward the cost of rare losses.

## 3. Audit the losses that should have been rare

In an exploratory high-confidence subset of 2,045 simulated purchases, the sum of estimated loss probabilities implied about seven reversals. The sample produced 19, spread across 18 dates.

![The historical study observed 19 reversals against about 7 expected in a high-confidence sample](figures/favorite-reversals.svg)

| Calibration check | Finding |
| --- | ---: |
| Expected reversals | 6.97 |
| Observed reversals | 19 |
| Observed to expected ratio | About 2.7× |
| Descriptive 95% block interval for the ratio | 1.72–3.84 |

The gap could reflect estimation error, how markets entered the sample, or the information that was available at the time. The comparison establishes underestimation in this selected cohort. It cannot isolate a single cause or supply a universal correction.

## 4. Distinguish a better price from a safer position

A separate study asked whether more detailed book information could improve two different predictions. AUC measures how well a forecast ranks positives above negatives. A value of 0.5 corresponds to chance ranking.

| Outcome to predict | Cases | Baseline AUC | Expanded AUC | Change |
| --- | ---: | ---: | ---: | ---: |
| Obtaining a lower purchase price | 2,316 | 0.639 | 0.719 | +0.080 |
| Losing at settlement, conditional on a fill | 2,193 | 0.667 | 0.670 | +0.003 |

The expanded information helped identify a lower purchase price. For settlement losses, the improvement in ranking was tiny and the probability score worsened slightly. The second comparison contained only 42 losses. This is a different sample from the calibration audit.

## 5. Test the margin on new dates

The frozen four-day test produced 229 wins and four losses. With the same costs and purchases, replacing one win with one loss changes the win rate from **98.28% to 97.85%** and wipes out the positive result. This counterfactual measures sensitivity. The probability of the next reversal remains uncertain.

A later six-day study tested ways to reduce the damage. One comparison reduced losses, yet the portfolio remained negative under every tested variation in that study. The benefits of leaving a losing position and taking the opposite side must be measured separately.

**Research decision.** Treat the accuracy result as incomplete without the loss distribution, cost sensitivity and number of independent dates. The evidence does not justify assuming a stable margin.

[Explore the protection and selection experiments](favorite-tests.md) · [Compare the evaluation periods](validation.md) · [Jump](jump.md)
