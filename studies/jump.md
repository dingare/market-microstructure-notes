# Jump | Was there any move left to capture?

[Research map](../README.md#research-map) · [25 comparisons](jump-tests.md) · [Shared evaluation](validation.md)

When I traded by hand, BTC would jump and the contract would seem to lag. By the time I tried to buy, the quote had often moved. [OpenMarket's study of synchronized feeds](../references.md#jump-and-the-problem-of-two-clocks) gave me a reason to question the sequence I thought I had seen. **How much of that move could I still buy?**

## 1. What should happen after a shock?

Near the settlement target, a sudden price change can switch the likely winner. A trader who recognizes the new odds before other participants revise their quotes might still buy at the old price.

Three explanations predict different behavior after the first observable quote.

| Explanation | What should we observe next? | What would weaken it? |
| --- | --- | --- |
| Slow adjustment | The contract keeps moving in the same direction. | The remaining move is smaller than the cost of participating. |
| Overshoot | Some of the initial price change reverses. | The recovery occurs before a buyer can obtain the favorable quote. |
| Prompt adjustment | The contract moves with Bitcoin, leaving little predictable movement. | A net gain persists on later dates under realistic timing assumptions. |

In the broad historical comparison, both following and opposing the move lost after costs. One narrower group looked positive once we had seen the results. Even its unadjusted uncertainty interval included zero. We treated that group as a reason to investigate how prices changed, with an independent test still required.

## 2. Was the old price still available?

One possible explanation for an apparent lead was data timing. A Bitcoin feed can appear to move before an exchange feed because the two systems record different clocks. If the gap also appears during ordinary periods, it provides weak evidence for an opportunity tied specifically to jumps.

We revisited 173 selected cases across 43 dates. By the decision point, the best asking price had changed in **163 cases**. The other ten had a size change. A short apparent lead also appeared away from the selected events.

This weakened the claim that an untouched quote explained the opportunity. It left open whether the new quote had adjusted enough. [The clock audit](../notes/evidence-limits.md) explains why the data could not establish which feed one observer would have received first.

## 3. Keep missed opportunities in the sample

A separate replay followed **678 simulated attempts**. We measured how far the contract midpoint had moved in the direction of the initial shock before simulated arrival. What would a study miss if it kept only completed purchases?

![The median midpoint move was one cent on fills and ten cents on misses with comparable quotes](figures/jump-selection.svg)

Of the 678 attempts, **256 filled and 422 missed**. That leaves 37.8% of the original attempts in a fills-only analysis. Comparable quotes were available for 380 of the misses. The remaining 42 stay in the attempt count, with unknown price changes.

**The median move was ten times larger among observable misses.** A rapidly moving quote can both create an impressive chart and prevent a simulated purchase at the earlier price. The two groups therefore differ in a way that matters for the research question.

We cannot treat the missed moves as foregone profits. We do not know the price at which those attempts could have filled, or the subsequent outcome at that price.

## 4. Would reversing the idea or waiting longer help?

**Test the opposite direction.** If the first move overshot, the other side should have recovered. Across 1,473 completed round trips in a separate experiment, it did. The average recovery was 0.46¢ per contract at the midpoint. Crossing the spread cost 0.83¢, leaving a loss of 0.37¢ before fees. Fees added another 2.37¢ of cost. The [full comparison](../costs.md) explains why eliminating fees would still have left a loss.

**Change the holding period.** Comparing two unrelated sets of completed trades would mix the effect of waiting with a change in which cases finished. We looked at 57 matched completions instead.

| Result with a longer hold | Cases |
| --- | ---: |
| Improved | 16 |
| Worsened | 17 |
| Unchanged | 24 |

One observation explained most of the total gain. The count alone cannot tell us whether waiting pays, because gains and losses can differ in size. The concentration shows why we could not rely on that historical average. A separate check found that looking only at successful early sales hid losses on positions left to settle.

These were exploratory comparisons with different samples. They explain potential failure modes. They cannot be pooled into a single return estimate. [Rebound, timing and holding-period tests](jump-tests.md)

## 5. What was left on new dates?

We fixed the candidate before scoring four previously unused dates. Two measurements came out of the same 384 markets.

| Measurement | Result | Interpretation |
| --- | --- | --- |
| Quote reaction | 183 of 184 usable pairs moved with the shock | The contract had already responded. |
| Candidate simulation | 15 attempts, eight misses, seven fills, four wins | The aggregate result after fees was negative. |

The 184 quote pairs belong to a diagnostic. The 15 attempts belong to a strategy test. They are different counting units. Treating 183 out of 184 as a trading win rate would answer the wrong question.

The fixed candidate also lost before fees. Explicit fees accounted for about 21% of its final loss. Removing the largest losing settlement would reverse the sign, which shows how little seven fills can tell us about the long run. We kept that loss in the result.

**Research decision.** Measuring missed opportunities revealed where the apparent advantage was largest. The next test would record both feeds on one clock, keep every eligible attempt and evaluate a fixed comparison on fresh dates. Seven fills leave the long-run margin uncertain.

[Post-jump continuation and reversal](post-jump.md) · [Entry and exit robustness](exit-robustness.md) · [Next study — What if almost every purchase wins?](favorite.md)
