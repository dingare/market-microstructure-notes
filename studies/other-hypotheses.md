[Research map](../README.md#research-map) · [Jump](jump.md) · [Favorite](favorite.md)

# Other Kalshi hypotheses | What did the controls rule out?

The first question was whether a digital payoff could be forecast more accurately than a quoted market probability. The second was whether a forecasting advantage would survive trading costs. These comparisons explain why several plausible ideas stopped at the research stage.

## Forecast quality

A simplified digital option pays one dollar when a specified event occurs. In these historical contracts the event depends on a closing average. As settlement approaches, the fixed part of that average grows. A change in BTC therefore has different implications depending on when it occurs and where the reference stands relative to the target.

The test pairs forecasts on the same eligible observations and scores them against official outcomes. For a binary outcome the Brier score is the mean squared probability error. Lower is better.

| Test | What changed? | Result |
| --- | --- | --- |
| K01 · Remaining uncertainty | Compare a simple estimate with a more flexible alternative. | The alternative improved the simpler estimate. The market midpoint scored better than both. Historical trades lost at all three observation points studied. |
| K02 · Information implicit in market quotes | Compare estimates of the next quote adjustment. | The extra information increased average absolute error in the main comparison. Descriptive information did not translate into better forecasts. |
| K03 · Additional history | Expand the forecast on 4,999 matched contracts. | Brier error rose from 0.130351 to 0.130477. The expansion improved on 24 of 53 days. |
| K04 · Interactions | Allow relationships between predictors to vary together. | Brier error rose again to 0.130551. A direct midpoint benchmark scored 0.129887 on this sample. |
| K05 · Individual contributions | Remove groups and repeat a paired evaluation. | None of eight exploratory comparisons showed robust positive improvement after adjusting for multiple comparisons. |
| K06 · Finer sampling | Measure whether a faster view detected more changes and reduced error. | More changes were visible. Directional and settlement errors still rose slightly. |
| K07 · Event alignment | Compare changes before and after a detected transition. | Much of the movement had occurred before detection. The subsequent mean change was small relative to the spread. |

The scores are close. To judge whether the difference was reliable, we checked how it varied across dates. The [paired interval](../notes/paired-inference.md) for K03 included zero. The [forecast comparison](../notes/forecast-comparison.md) explains the split and denominators.

## Opening behavior

| Test | Historical comparison | Judgment |
| --- | --- | --- |
| K08 · Early versus terminal outcome | The same starting observations produced a positive result at settlement and a loss after a short round trip. | An additional spread and fees changed the economics. |
| K09 · Breakouts and reversals | Directional movement was detectable in some groups. Trading costs exceeded it in the comparisons. | No reliable net improvement |
| K10 · Comebacks | A selected subgroup was positive while the broad control lost. | The evidence for a general turnaround discount was weak. |
| K11 · Stability across observation times | Performance weakened sharply when the observation time varied. The ordering of 541 related alternatives had a rank correlation of −0.049 across two periods. | [Poor rank stability](../notes/rank-stability.md) |
| K12 · Calendar boundaries | Quote activity rose around a recurring time boundary on all 14 dates studied. Other boundaries had larger bursts. | This did not explain the unusually strong result at the selected time. |
| K13 · Earlier market direction | A historical association changed sign across periods. Allowing any of 16 alternatives to win made the observed result much less unusual. | [Selection sensitivity](../notes/search-selection.md) |
| K14 · Continuation versus leaving a position | Some short-term direction was predictable. Once the available exit price was considered, the difference in holding outcomes was small. | Limited decision value |
| K15 · Locked continuation test | The only early candidate to clear its original screen lost on the locked 25-day test. Eight days were profitable. | Rejected on the locked test |

K15 concerns an earlier continuation candidate. The later [Jump and Favorite evaluation](validation.md) used different specifications and dates. Counting the two evaluations as repeated tests of a single idea would misstate the evidence.

## Order book and relative value

| Test | Observation | Decision |
| --- | --- | --- |
| K16 · Following a sweep of the book | The short-horizon comparison was negative on each of 14 days. Holding until settlement also lost in aggregate. | No support under the historical assumptions |
| K17 · Reversal after liquidity returned | Some attractive quotes had disappeared by the time they could be evaluated. Both delay comparisons lost after fees. | The rebound did not translate into a net gain. |
| K18 · Near the target | A small directional change in the midpoint disappeared when comparing available buying and selling prices. Even the zero-delay sensitivity case lost after fees. | The spread mattered more than direction. |
| K19 · Related contracts with a shared expiry | In 96 expiry groups across four dates, four apparent opportunities survived the initial fee check. None could be completed at the observed terms in replay. | No demonstrated locked gain |
| K20 · Related contracts with uncertain payouts | Only seven paired outcomes completed in one comparison. A single outcome accounted for more than the aggregate gain. | Sample too small to establish repeatability |

Historical observations can share the same market, event and date. These rows record research questions. They should not be counted as independent trials.

[Jump experiments](jump-tests.md) · [Favorite experiments](favorite-tests.md) · [Polymarket study](polymarket.md)
