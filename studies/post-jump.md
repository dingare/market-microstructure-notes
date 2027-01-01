# After a Bitcoin jump, what remained to trade?

[Kalshi research](../README.md#kalshi-research) · [Original Jump study](jump.md) · [Entry and exit tests](exit-robustness.md)

When I saw the contract price move again after a BTC shock, I wanted to know whether to follow the move or look for a reversal. I separated three questions. How much had the book moved already? Could I identify the next move early enough? Would a buyer recover the cost of crossing the spread?

## Reconstruct the price path before selecting fills

I scanned 6,640 markets on 70 historical dates. For the descriptive comparison I kept 2,194 markets with usable books at every observation. For upward BTC moves I tracked the YES midpoint, and for downward moves the NO midpoint. This keeps the sign consistent.

| Stage in the replay | Mean midpoint change from before the shock |
| --- | ---: |
| Shock registered on the underlying clock | +13.35¢ |
| Assumed receipt of the observation | +13.85¢ |
| Simulated purchase arrival | +13.81¢ |
| First simulated sale arrival | +13.32¢ |

The market had already made most of its move by the time the underlying registered the shock. From purchase to sale arrival, **896 midpoints rose, 1,048 fell and 250 stayed unchanged**. If BTC continued in the original direction, the contract gained another 2.64¢ on average. Otherwise it lost 3.16¢. That split uses future BTC prices and serves only to explain the historical average.

## How much warning was usable?

In a separate 53-day replay I asked how often a warning preceded a same-direction shock. I then required the warning to arrive early enough for a simulated purchase to reach the exchange before the shock. The denominator stays fixed within each row.

![A richer warning raised the directional hit rate from 8.64% to 15.31%. With enough lead time the rates were 1.22% and 1.23%.](figures/jump-warning.svg)

| Warning comparison | Simulated submissions | Directional hits | Hits with sufficient lead |
| --- | ---: | ---: | ---: |
| Baseline | 10,626 | 918 (8.64%) | 130 (1.22%) |
| Expanded | 4,873 | 746 (15.31%) | 60 (1.23%) |

The expanded warning improved the hit rate by 6.67 percentage points. At the assumed arrival time the gap was about **0.01 percentage point**. The two designs generated different sets of warnings. The expanded design had higher precision and fewer total hits. Even a timely warning still needs a fill at a usable price.

## Compare following and fading on the same opportunities

In the earlier 70-day study, both directions started from 2,234 eligible submissions after a repricing. Entry and exit availability differed by side.

| Direction | Simulated purchases | Completed round trips | Left to settle | Net after costs |
| --- | ---: | ---: | ---: | --- |
| Follow | 1,506 | 1,501 | 5 | Negative |
| Fade | 1,482 | 1,473 | 9 | Negative |

The fade captured a **0.46¢ average midpoint recovery** on completed round trips. Crossing the spread cost 0.83¢ before fees. The [cost breakdown](../costs.md#what-a-rebound-was-worth-at-the-available-price) accounts for both sides of the trade. The descriptive sample above required complete quotes at every stage. The simulation retained unsuccessful attempts, so the counts differ.

**What changed in my research.** I now evaluate a forecast against the time available to act on it. The studies above reuse historical dates. The [separately frozen four-day test](validation.md) applies only to the candidate specified for that test. It does not validate these warning variants.
