# Can a better probability forecast close the gap to the market?

[Kalshi research](../README.md#kalshi-research) · [Independent checks](path-and-strike.md) · [Favorite strategy](favorite.md)

**Recalibration closed 46.8% of the Brier score gap to the quoted midpoint** on 16,712 paired observations. The midpoint still led. The largest practical question for a buyer of favorites was where the remaining errors occurred.

## Begin with the outcome that pays

I scored the predicted probability of YES against the official zero-or-one settlement. A Brier score averages squared probability errors. Lower is better. Each contract supplies one outcome, even when I forecast it at several times.

In a 53-day historical panel, I made three forecasts on each of 5,032 contracts. Would matching the recent BTC path more closely help? The path-based model moved YES estimates by an average of 0.86 percentage points in absolute terms. Its Brier score rose from 0.198633 to 0.198791. The paired difference was +0.000158 with a 95% interval of +0.000024 to +0.000289. On earlier dates the difference had the opposite sign and its interval included zero.

That comparison suggested a simpler question. Was the forecast putting too much confidence on whichever side it already favored?

## Recalibrate using only outcomes available at the time

I estimated the adjustment each day using prior forecasts and published settlements. When a result arrived after a fitting cutoff, it entered only a later fit. Delaying all labels an extra day barely changed the main score, from 0.198102 to 0.198100.

| Historical panel in 2026 | Forecasts | Original Brier | Recalibrated | Paired change and 95% interval |
| --- | ---: | ---: | ---: | ---: |
| Apr 22 – Oct 1 | 41,862 | 0.193928 | 0.193907 | −0.000021 [−0.000149, +0.000094] |
| Oct 23 – Dec 14 | 15,096 | 0.198633 | 0.198102 | −0.000531 [−0.000915, −0.000176] |
| Oct 2 – Nov 30, eligible quotes | 16,712 | 0.198449 | 0.197850 | −0.000599 [−0.000910, −0.000308] |

The adjustment improved the score on **33 of 53 dates** and at all three observation times in the second row. Log loss, which penalizes confident mistakes more heavily, fell from 0.577269 to 0.575998.

Only the last row supports the paired market comparison here. The midpoint scored **0.197167**. The gap narrowed from 0.001282 to 0.000683, a 46.8% reduction using unrounded scores. The remaining gap had a paired 95% interval of +0.000141 to +0.001257. The book could contain fresher information than the underlying feed in the replay.

## Look for errors an average can hide

I grouped forecasts by their **original** confidence in the favored side, keeping the same observations in each row before and after calibration.

| Selected confidence bands | Forecasts | Original | Recalibrated | Observed win rate |
| --- | ---: | ---: | ---: | ---: |
| 60–70% | 3,803 | 64.90% | 63.07% | 63.24% |
| 70–80% | 2,970 | 74.82% | 72.06% | 70.30% |
| 80–90% | 2,316 | 84.88% | 81.76% | 82.51% |
| 90–95% | 986 | 92.48% | 89.83% | 91.58% |

The middle bands moved closer to observed win rates. In the highest band shown the adjustment went too far. A single improvement in overall score can mask a worse estimate for the most expensive purchases.

**Tail risk has two meanings.** Of the 15,096 forecasts, 338 were followed by a decline to the fixing average of at least twice the estimated scale of the remaining move. Several forecasts can refer to the same decline. A drop can still leave BTC above the strike. Among 124 forecasts with the strike far below spot, YES lost just once. On an earlier panel it lost nine times in 489 such forecasts. Those small counts limit any claim about deep favorites. The [separate audit of simulated purchases](favorite.md#3-audit-the-losses-that-should-have-been-rare) investigates what happened after selection.

**Evidence boundary.** Recalibration was proposed after inspecting historical errors. The second and third rows of the historical comparison share 39 dates. Rolling estimation respects information timing, but it cannot make a new hypothesis independent of the dates that suggested it. The next test should retain a market benchmark and score high-confidence forecasts on untouched dates.
