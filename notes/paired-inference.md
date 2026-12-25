[Research notes](../README.md#research-notes) · Forecast evaluation and statistical inference

# Could one unusual day explain the result?

**The average difference stayed negative when any single day was omitted.** A resampling analysis nevertheless left room for a small positive effect. The tests answer different questions.

## Define the quantity first

For each of the [4,999 matched contracts](forecast-comparison.md), subtract the expanded forecast's squared error from the baseline's squared error. A positive mean favors expansion. The observed mean was −0.000126.

Contracts from the same day share market conditions. Treating all rows as independent would discard that structure. The analysis grouped paired differences by day, resampled contiguous blocks of dates and used the same dates for both forecasts. Each resample retained the contract weights.

## Compare three diagnostics

| Diagnostic | Result | Question it addresses |
| --- | ---: | --- |
| Full-sample mean | −0.000126 | How large was the observed difference? |
| Range after omitting one date at a time | −0.000165 to −0.000089 | Could a single date reverse the sign? |
| Paired 95% block interval | −0.000381 to +0.000110 | How sensitive is the mean to different combinations of dates? |

The leave-one-date-out range is narrow because each iteration keeps almost the entire sample. The block interval allows whole stretches of market conditions to appear more or less often. Both results can hold at once.

## A second check on multiple comparisons

In eight exploratory ablations, one unadjusted interval lay wholly below zero. After adjusting across all eight comparisons, its interval extended from −0.000258 to +0.000007. None of the eight showed a robust positive contribution. Overlapping groups also prevent adding the individual differences together.

The primary comparison did not clear the prespecified requirement of a positive lower bound. The interval describes uncertainty in existing forecast errors. It does not capture every earlier research choice or the uncertainty of training a fresh model on new data.

---

Sources include historical Kalshi markets, KACData, BRTI and underlying market observations. Only aggregate forecast diagnostics are reported.

[All notes](../README.md#research-notes) · [Next → How often did a 95% interval contain the outcome?](interval-coverage.md)
