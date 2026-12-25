[Research notes](../README.md#research-notes) · Forecast evaluation and statistical inference

# How often did a 95% interval contain the outcome?

**The nominal 95% intervals missed about one observation in five.** The gap persisted on each of the four research days. This was an exploratory Polymarket calibration check.

## Build a common evaluation sample

The study assessed uncertainty at predefined observations across 1,147 markets. It kept 3,405 forecasts with comparable outcomes. Using a common sample avoids choosing forecasts because a particularly large move happened later.

For each forecast, the test recorded whether the archived terminal reference fell inside the interval. Observations near the end of the market used the available archived reference, which introduces some measurement uncertainty.

| UTC date in 2026 | Forecasts | Empirical coverage |
| --- | ---: | ---: |
| August 14 | 855 | 74.39% |
| August 15 | 858 | 77.51% |
| August 16 | 853 | 83.12% |
| August 17 | 839 | 76.76% |
| **All dates** | **3,405** | **77.94%** |

## Read the misses

Observed coverage fell **17.06 percentage points** below the nominal level. The observed miss rate of 22.06% was roughly 4.4 times the nominal 5%. Even the best day missed the coverage target by almost 12 percentage points.

The average standardized error was close to zero while the dispersion was much larger than expected. A forecast can be approximately centered yet express far too much confidence.

Repeated forecasts within a market share a terminal observation. Four dates provide little information about variation across market environments. The table supports a diagnosis of undercoverage on this sample, with no single cause established. A useful follow-up would check both coverage and interval width on unused dates. Arbitrarily wide intervals can always raise coverage.

---

Source data include [PMData](https://pmdata.dev) · [BTC order book dataset](https://huggingface.co/datasets/mileswangs/polymarket-btc-updown-5m-orderbook-tick-data) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Analysis and aggregate tables by the author. Official market records via [Polymarket](https://docs.polymarket.com/market-data/discover-markets).

[All notes](../README.md#research-notes) · [Next → How much does searching change the evidence?](search-selection.md)
