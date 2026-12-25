[Research notes](../README.md#research-notes) · Forecast evaluation and statistical inference

# How much does searching change the evidence?

**A result that looked unusual on its own became common when the comparison included all 16 candidates.** This was a retrospective check on selection in a Kalshi study.

## Recreate two questions

Take an observed result chosen after comparing alternatives. How often would a particular candidate reach that result under a zero-mean reference? How often would *any* candidate in the comparison reach it?

The historical analysis put all candidates on the same 53-day calendar, retaining inactive days with zero contribution. It centered each daily series on its own mean. It then drew contiguous blocks of dates and used the same draws for every candidate. This preserved shared conditions across alternatives.

## Count exceedances

| Statistic in each of 10,000 draws | Draws reaching the observed benchmark | Frequency |
| --- | ---: | ---: |
| One candidate, considered alone | 323 | 3.23% |
| Largest mean across 16 candidates | 4,726 | 47.26% |
| Largest standardized mean across 16 candidates | 3,025 | 30.25% |

The first two rows use the same scale. Changing which candidate can win increased the observed frequency by **44.03 percentage points**. The last row asks a different question by scaling each candidate's mean by its own estimated uncertainty.

## What the comparison leaves out

The 16 alternatives shared dates and observations. Repeating the calculation with independent draws for each alternative would change their dependence structure. The family also omits choices made earlier in the research process.

These frequencies describe reference distributions under specific assumptions. They cannot tell us the probability that an idea is overfit. A separate [rank stability check](rank-stability.md) examines how well an ordering carried over to another period.

---

Sources include historical Kalshi market records and KACData order book and trade archives.

[All notes](../README.md#research-notes) · [Next → Did the ranking hold up on later dates?](rank-stability.md)
