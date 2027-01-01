# How much of the edge survived?

[Overview](README.md) · [Jump](studies/jump.md) · [Favorite](studies/favorite.md) · [Continuation](studies/continuation.md)

**Favorite retained 55.2% of its pre-fee gain in the four-day simulation.** We used the same accounting approach to find out where the other strategies gave up their advantage. For Jump and Continuation, removing fees alone would still leave a loss on held-out dates.

[Follow the move or trade the reversal?](studies/post-jump.md) · [Which purchases filled?](studies/adverse-selection.md) · [What happened to unsold positions?](studies/exit-robustness.md)

## What a rebound was worth at the available price

In an exploratory [Jump reversal study](studies/jump.md#4-would-reversing-the-idea-or-waiting-longer-help), the midpoint bounced in the predicted direction. Here is what happened to that movement across **1,473 completed round trips**, averaged per contract.

| Step | Effect | Amount left |
| --- | ---: | ---: |
| Recovery measured at the midpoint | +0.46¢ | +0.46¢ |
| Crossing the spread on the round trip | -0.83¢ | -0.37¢ |
| Simulated fees on both sides | -2.37¢ | **-2.74¢** |

The running amounts use rounded components. Even with zero fees, the spread cost about 1.8 times the bounce. Nine additional purchases settled without a completed round trip. Including them made the aggregate result slightly worse. These figures describe the rebound experiment alone.

## How fees affected each strategy

The next three results come from fixed specifications on dates held out for each candidate. Here, the starting point is the simulated purchase or sale price. The spread is already reflected in those prices. Subtracting it again would double count it.

| Historical test | Before explicit fees | Fee impact | After fees |
| --- | --- | --- | --- |
| Favorite · Kalshi | Positive | 44.8% of the pre-fee gain | 55.2% of the gain remained |
| Jump · Kalshi | Negative | 21.3% of the final loss | The other 78.7% was already lost before fees |
| Continuation · Polymarket | Negative | 54.6% of the final loss | The other 45.4% was already lost before fees |

**The denominators differ.** For a gain, divide fees by the result before fees. For a loss, divide fees by the absolute final loss. These shares explain the change in each simulation. They are neither returns on capital nor exchange fee rates. Only Jump and Favorite share the same four evaluation days.

## Which opportunities did the buyer actually get?

Removing fees holds the simulated fills fixed. A different way of buying could also change which contracts were acquired. In one Favorite comparison, being more selective missed 444 purchases but retained all seven reversals in that subset. In another Jump study the median move was ten times larger on observable misses than on fills.

I left missed opportunities out of the cash calculation. Their hypothetical purchase prices are unknown. That uncertainty is part of the result.
