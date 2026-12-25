[Research notes](../README.md#research-notes) · Forecast evaluation and statistical inference

# Did more information improve the forecast?

**The expanded forecast improved on 24 of 53 days.** Over the full sample, both measures of forecast error increased slightly. A separate extension allowing interactions also failed to improve the average score.

## Keep the comparison on the same contracts

The Kalshi panel contained 7,024 Bitcoin contracts. Of the 1,992 contracts in the initial period, 1,962 had usable observations. The evaluation period contained 5,032 contracts. Removing 33 with invalid quotes left 4,999, including 2,392 positive outcomes.

Each evaluation day used only earlier dates for estimation and standardization. Every comparison used the same eligible contracts, with one forecast per contract. That pairing matters. If one forecast dropped difficult cases, a lower average loss might simply reflect an easier sample.

## Two ways to score the same forecasts

The Brier score averages squared probability errors. Log loss penalizes confident mistakes more heavily. Lower values are better for both.

| Forecast | Brier score | Log loss | Days with lower Brier error than the preceding row |
| --- | ---: | ---: | ---: |
| Baseline | 0.130351 | 0.400902 | — |
| Expanded | 0.130477 | 0.401114 | 24 / 53 |
| Expanded with interactions | 0.130551 | 0.401465 | 23 / 53 |

Subtracting the expanded Brier score from the baseline gives **−0.000126**. The score gives equal weight to each contract. The daily count gives equal weight to each date. Neither comparison favored expansion.

## Where the story changes

On the final 384 contracts the Brier difference turned positive (+0.000140), while the log-loss difference remained negative (−0.000018). This short segment had already featured in other research. Treating it as fresh confirmation would overstate the evidence.

The natural next question is how much uncertainty surrounds a difference this small. [Paired inference and sensitivity checks](paired-inference.md) use the same forecasts.

---

Sources include historical Kalshi markets, KACData, BRTI and underlying market observations. Only aggregate forecast diagnostics are reported.

[All notes](../README.md#research-notes) · [Next → Could one unusual day explain the result?](paired-inference.md)
