# Opening behavior | Would yesterday’s winner still win?

[Research map](../README.md#research-map) · [Kalshi comparisons](other-hypotheses.md#opening-behavior)

An early quote can tell us something about the final winner even when the next move is hard to predict. We tested that idea by comparing two ways to value the same purchases.

## What did the first move predict?

Near the open, participants have a new target and a short window in which to price the probability of finishing above it. A burst of quote changes could reflect information still working its way through the market. It could also reflect ordinary activity around a clock boundary.

Across 1,399 simulated purchases on 53 dates, holding to settlement earned a positive aggregate result after fees. Selling the same purchases early lost about **3.5 times the amount the hold earned**. An early sale incurred another spread and fee, and gave up the subsequent price path. That comparison cannot attribute the full change to costs.

Holding made money on 30 of 53 days, yet a block interval for average daily performance included zero. That made it especially important to check whether nearby observations told the same story.

## Keep the winners fixed

We ranked 541 related variations in two historical periods. A fresh list of winners in each period would guarantee an impressive top group twice. Instead, we carried the first period's 54 leaders into the second without replacing them.

| Diagnostic | Observation |
| --- | --- |
| Average result of those 54 in the first period | Positive |
| Average result of the same 54 in the second period | Negative |
| Correlation across all 541 ranks | −0.049 |

The ordering barely carried over. The slight negative sign gives little reason to reverse the ranking either. Both periods had been seen, so this was a [retrospective stability test](../notes/rank-stability.md).

## How much did the search matter?

A separate comparison explored 16 alternatives on a common 53-day calendar. Resampling the same blocks of dates for all candidates preserved their shared conditions. Across 10,000 draws under a zero-mean reference, a single candidate reached the historical benchmark in **3.23%** of draws. Allowing any of the 16 to reach it raised that to **47.26%**.

Both comparisons used the same scale. The change came from who was allowed to win. These [reference frequencies](../notes/search-selection.md) describe this search exercise. They cannot tell us the probability that an individual strategy is overfit.

## Decision

Holding to settlement earned a positive aggregate result in the exploratory sample. Stability across observation times remains the question to test. In a separate locked test, an earlier continuation candidate was profitable on eight of 25 days and lost in aggregate. That candidate had its own selection process. It cannot serve as an independent test of the 541 alternatives.

A more convincing evaluation would choose the question and comparison family before observing new dates, then report the full family alongside the selected result.

[Compare with the fixed Polymarket evaluation](continuation.md)
