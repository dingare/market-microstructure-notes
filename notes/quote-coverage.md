[Research notes](../README.md#research-notes) · Liquidity and market microstructure

# Which seconds disappear from a spread estimate?

**A tenfold narrowing of the median spread coincided with a fall in valid two-sided coverage from 96.9% to 26.8%.** The denominators explain how both observations can be true.

[One-page visual summary (PDF)](../pdf/quote-coverage.pdf)

## Count every second before measuring the spread

The Kalshi sample covers 5,696 Bitcoin markets with 15-minute contracts from October 2 through November 30, 2026 UTC. The study counted each reconstructed second once. A spread required a consistent, uncrossed, two-sided quote that passed freshness checks.

| Period | All seconds | Valid | Excluded | Median spread when valid |
| --- | ---: | ---: | ---: | ---: |
| First 14 minutes | 4,784,640 | 4,635,215 | 149,425 | 1.0¢ |
| Final minute | 341,760 | 91,434 | 250,326 | 0.1¢ |
| Full sample | 5,126,400 | 4,726,649 | 399,751 | 1.0¢ |

One minute occupies 1/15 of a contract's life, or 6.7%. Yet 250,326 / 399,751 = **62.6% of all excluded seconds** occurred in that minute. On average, only 91,434 / 5,696 = **16.05 seconds** in the final minute contributed a spread. Those seconds need not be consecutive.

## Account for every exclusion

| State across the full sample | Seconds |
| --- | ---: |
| Empty side | 332,154 |
| Inconsistent state pending a replacement snapshot | 40,442 |
| Locked or crossed | 14,605 |
| Missing | 12,545 |
| Stale | 5 |
| **Total** | **399,751** |

An empty side explains 83.1% of exclusions across **both periods combined**. This breakdown cannot tell us that the same proportion applied in the last minute. An empty side may reflect market conditions as the outcome becomes clearer.

The median answers a conditional question. A reader also needs the chance of observing a valid pair in the first place. [Displayed depth](displayed-depth.md) adds a third dimension to that comparison.

---

Sources include historical Kalshi market records and KACData order book and trade archives.

[All notes](../README.md#research-notes) · [Next → How much size sat behind the tighter spread?](displayed-depth.md)
