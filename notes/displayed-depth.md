[Research notes](../README.md#research-notes) · Liquidity and market microstructure

# How much size sat behind the tighter spread?

**The best quote and the nearby book told different stories.** In the 60-day Kalshi sample, the median size at the best quote fell sharply in the final minute. More size was visible when the measurement included nearby levels.

## Use the same side convention

For each valid second, take the smaller displayed quantity across the two sides. Measure it first at the best price, then across levels within two cents of each side's own best quote. Report the median across seconds for each measure. This is a description of displayed liquidity.

| Median quantity in contracts | First 14 minutes | Final minute | Relative change |
| --- | ---: | ---: | ---: |
| At the best quote | 2,109.67 | 225.00 | −89.3% |
| Across nearby levels | 10,662.85 | 12,483.51 | +17.1% |

The top row compares 225.00 with 2,109.67. The second compares 12,483.51 with 10,662.85. The rows report separate medians. Subtracting one median from the other would not recover the median quantity away from the best quote.

## How representative was the typical second?

Across all valid seconds, the 10th, 50th and 90th percentiles of quantity at the best quote were 151.03, 2,077.79 and 6,459.91 contracts. The upper percentile was roughly 43 times the lower one. A single median conceals much of that variation.

Only 26.8% of final-minute seconds had a valid two-sided quote. The comparison mixes changes in the book with changes in which observations survived. It cannot establish that size moved between levels within individual markets or that displayed quantities were available to a particular participant.

[See the population behind the estimates](quote-coverage.md) · [Compare volume and depth](volume-and-depth.md)

---

Sources include historical Kalshi market records and KACData order book and trade archives.

[All notes](../README.md#research-notes) · [Next → Were the busiest hours also the deepest?](volume-and-depth.md)
