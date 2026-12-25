[Research notes](../README.md#research-notes) · Liquidity and market microstructure

# Were the busiest hours also the deepest?

**The highest-turnover group and the deepest group were different.** Trading activity measures how often contracts change hands. A book snapshot measures quantity displayed at a particular instant. The same inventory can turn over repeatedly.

## Normalize the exposure

The 60-day Kalshi study grouped markets by opening hour in US Eastern time, accounting for daylight saving time. Four quarter-hour markets contribute one hour of exposure. Dividing official volume by actual exposure prevents scheduled maintenance from appearing as a fall in the rate of trading.

The depth measure takes the smaller displayed quantity across the two sides within two cents of their respective best quotes. It is a median across valid seconds. The four preserved hourly summaries below are ordered by turnover. The group labels denote rank within this table.

| Turnover rank | Contracts per trading hour | Median depth in contracts | Valid quotes |
| --- | ---: | ---: | ---: |
| 1 | 16,936,154 | 9,559 | 92.87% |
| 2 | 16,903,367 | 9,377 | 91.24% |
| 3 | 14,910,154 | 13,898 | 92.04% |
| 4 | 7,735,262 | 9,492 | 93.51% |

## Read two comparisons

The first group traded 13.6% more volume per hour than the third, yet had 31.2% less median depth. Turnover in the first group was more than twice that of the fourth group, while their median depths differed by less than 1%.

These are selected hourly summaries. Four groups cannot establish the correlation across the full day, a recurring hourly pattern or a cause for the difference. They do show why volume alone can give the wrong ordering of displayed depth.

[How depth changes within a market](displayed-depth.md)

---

Sources include historical Kalshi market records and KACData order book and trade archives.

[All notes](../README.md#research-notes) · [Next → What would establish that one market led another?](evidence-limits.md)
