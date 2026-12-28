[Research map](../README.md#research-map) · [All Jump tests](jump-tests.md) · [Shared validation](validation.md)

# Jump | When BTC moves first, what can a trader still capture?

**Finding.** A BTC shock often coincided with a large move in the contract. The most attractive moves were disproportionately hard to capture. A promising result found during exploration turned negative on four previously unused dates.

## 1. Where the idea came from

A small move near a binary contract's target can change the chance of winning substantially. That suggested two competing explanations for a sudden change in the quote.

- **Delayed adjustment.** The underlying has moved, but the contract still reflects part of the previous information. Further movement in the same direction might follow.
- **Overshoot.** Participants have already pushed the quote too far. A reversal might follow.

A third explanation is simpler. Both prices could already reflect the news by the first usable observation. Even a correct forecast of the direction could be worth less than the cost of crossing the spread.

## 2. Establish the order of events

The first comparison separated three moments. When did BTC move? When did the contract quote change? What price remained available in the historical replay?

A timing study revisited 173 selected cases across 43 dates. In **163 of 173 cases (94.2%)** the displayed ask had already changed by the decision point. Size or price had changed in all 173. A brief lead on source timestamps also appeared away from the selected events.

This weakens the explanation that an old, untouched quote produced the historical result. The sources lacked a common local receipt clock, so the study cannot establish an observer's real-time advantage. [Clock and coverage audit](../notes/evidence-limits.md)

## 3. Keep missed opportunities in the sample

A separate exploratory study examined 678 simulated attempts after large moves. It measured the change in the contract midpoint between the observation and simulated arrival, oriented in the direction of the move.

![Median midpoint changes of one cent for simulated fills and ten cents for observable misses](figures/jump-selection.svg)

| Outcome | Cases | Median move before arrival |
| --- | ---: | ---: |
| Simulated fill | 256 | +1¢ |
| Miss with a comparable quote | 380 | +10¢ |
| Miss without a comparable quote | 42 | Unknown |
| **All attempts** | **678** | **636 comparable observations** |

The largest apparent opportunities were often in the group that got away. The grouping itself depends on the price path. It describes selection in this replay and cannot estimate what would have happened if every attempt had filled. The one-cent and ten-cent figures measure changes in the midpoint. Neither measures profit.

## 4. Ask whether the result survives costs

In the original broad comparison, both following the move and taking the opposite side lost money after costs. A narrower group looked profitable **after the groups had been inspected**. Its uncertainty interval already included zero before accounting for that selection.

A different rebound study illustrates the problem. On completed round trips, the average rebound was 0.46¢ per contract. The spread alone cost 0.83¢. That left a shortfall of 0.37¢ before fees. A real bounce and an unprofitable simulation can coexist.

## 5. Evaluate the frozen candidate

In a four-day evaluation on 384 later markets, 183 of 184 usable quote pairs moved in the direction of the initial shock. The frozen candidate generated seven simulated fills, four of which won. Its aggregate result after fees was negative.

The quote pairs, selected attempts and filled positions answer different questions. Dividing 183 by 184 measures how often the quote had already moved. It says little about how often the next move could be predicted. Seven fills are too few to estimate a durable return.

**Research decision.** Keep the timing and selection diagnostics. The evidence does not establish a repeatable trading advantage. A stronger test would freeze a new evaluation before observing fresh dates, measure both feeds on one clock and account for every miss.

[Explore the variations and rejected explanations](jump-tests.md) · [Compare the two frozen studies](validation.md) · [Favorite](favorite.md)
