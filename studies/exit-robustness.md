# Did the strategy improve, or did the set of trades change?

[Kalshi research](../README.md#kalshi-research) · [Post-jump evidence](post-jump.md) · [Adverse selection](adverse-selection.md)

An earlier sale can lock in a gain, leave a different position unsold or free up capital for another purchase. Those effects can get mixed together in a backtest. I used three controls to identify which decisions actually changed the result.

## 1. Put the delay on the correct side of the fill

An order's measured round-trip time can include a wait before an order reaches the exchange and a wait after the exchange has acted. Only the first changes what is available for that order. The second can still delay later decisions.

I replayed the same jump hypothesis on 5,032 markets over 53 dates under alternative timing assumptions. I kept unsold exposure in the result by bounding its payout between zero and full settlement.

| Arrival assumption | Purchases | Completed exits | Unresolved at exit | Sign across the full payout range, after fees |
| --- | ---: | ---: | ---: | --- |
| Optimistic reference | 1,185 | 1,184 | 1 | Positive |
| Slower case A | 367 | 365 | 2 | Negative |
| Slower case B | 401 | 397 | 4 | Negative |
| Slower case C | 398 | 392 | 6 | Negative |

Even the most favorable payout on unsold positions could not rescue the three slower cases. Delaying only the acknowledgement in a separate fast-arrival comparison left the completed result positive. The archive cannot establish which timing assumption a trader could achieve.

## 2. Hold the original purchases fixed

In a separate early-exit study I compared holding to settlement with attempting to sell after repricing. I disabled re-entry to keep both policies on the same purchases. A successful exit required a bid that remained available at simulated arrival.

| Original purchase cohort | Sold early | Left to settle | Winners among those left | Hold all | Attempt early sale, settle the rest |
| --- | ---: | ---: | ---: | --- | --- |
| 203 purchases | 159 | 44 | 1 | Positive | Negative |
| 249 purchases | 208 | 41 | 0 | Positive | Negative |

In both cohorts the successful sales earned money in aggregate. The remaining positions more than offset those gains. Looking at settlement outcomes for the positions that did sell, 136 of 159 and 183 of 208 would have paid out. Selling them surrendered more value than the sales recovered on eventual losers. Restoring re-entry allowed 14 additional purchases in the first comparison and further reduced the result. Those purchases answer a different question from the value of selling the original 203.

## 3. Measure what happens when an exit is postponed

A third comparison started with **63 identical purchases**. The shorter holding policy left two positions unsold, while the longer one left four. Among the 57 purchases that both policies closed, extending the hold improved 16 outcomes, worsened 17 and left 24 unchanged. One case explained most of the total improvement. The paired 95% interval included zero.

The matched comparison isolates the change among positions that could be sold either way. It cannot value the positions missing from that comparison. To assess the full strategy I would keep the original purchases, account for every unresolved payout and then measure any new opportunities separately.

**Evidence boundary.** These are overlapping historical simulations on previously studied dates. They explain why a positive result can disappear under more demanding assumptions. They do not establish obtainable latency, queue priority or a profitable exit rule.
