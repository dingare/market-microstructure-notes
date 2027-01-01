# Which strategies can make money in Bitcoin prediction markets?

**Kalshi Systematic Trading Research** · [Strategies](#research-map) · [Seven Kalshi studies](#kalshi-research) · [Costs](costs.md) · [Research library](library.md) · [References](references.md)

Trading Bitcoin contracts by hand gave me three ideas to test. When Bitcoin jumped, the contract sometimes seemed slow to react. By the time I tried to buy, the quote had often moved. Could I still catch the next move? And when one side looked almost certain to win, did its price leave enough room for the occasional upset?

I turned those observations and [prior research](references.md) into three strategy studies on Kalshi and Polymarket. **Favorite showed the most promise on new dates.** It won 229 of 233 simulated positions over four held-out days and finished ahead after fees. One additional reversal would have erased that gain, making the frequency of upsets the key question for a longer test.

## Research map

| Strategy | Where an edge could come from | What the research uncovered |
| --- | --- | --- |
| [Favorite](studies/favorite.md) | Buyers may pay a premium for a comeback, leaving the likely winner underpriced. | Favorite retained 55.2% of its pre-fee gain over four held-out days. A separate study showed how to distinguish cheaper purchases from safer ones. |
| [Jump](studies/jump.md) | A sharp BTC move may leave an old quote available or trigger an overreaction. | In replay, the median move before arrival was ten times larger on observable misses than on fills. This helped explain why the biggest moves were hardest to capture. |
| [Continuation](studies/continuation.md) | When traders react in stages, one price move may predict another. | A profitable training result reversed on four held-out days. The directional advantage faded while measured costs stayed similar. |

[Compare the three strategies after costs](costs.md) · [See Jump and Favorite on the same 384 markets](studies/validation.md)

## Kalshi research

To find out where an advantage could survive, I tested three things separately. **Can I forecast the underlying risk? Can I improve on the market's probability? Can I obtain the price that makes the trade attractive?** These seven studies follow that sequence.

| Research question | What I found |
| --- | --- |
| [Which BTC volatility model works across horizons?](studies/volatility-horizons.md) | Across 21,419 quarter-hours, more training history improved the forecast of movement to settlement in eight of nine months. Short-term inputs helped predict variation along the path. |
| [How does market-implied volatility compare with realized volatility?](studies/implied-volatility.md) | Implied volatility was 3.3% above trailing hourly volatility on a paired geometric mean basis. The realized measure explained the next repricing more accurately. |
| [Can other contracts check the price?](studies/path-and-strike.md) | I matched 2,597 BTC path pairs and separately reconstructed 288 books to estimate prices without seeing the target quote. |
| [How well calibrated were settlement probabilities and tail risks?](studies/settlement-calibration.md) | Recalibration closed **46.8% of the Brier score gap** to the midpoint across 16,712 matched forecasts. The midpoint still led. |
| [After a jump, follow the move or trade a reversal?](studies/post-jump.md) | A warning improved the directional hit rate from 8.64% to 15.31%. Requiring time for simulated orders to arrive left 1.22% and 1.23%. |
| [When does a better fill signal adverse selection?](studies/adverse-selection.md) | Across 49 dates, cheaper simulated purchases lost at settlement 3.75% of the time versus 1.38% for other fills. The gap narrowed on four later dates. |
| [Do the entry and exit results hold up?](studies/exit-robustness.md) | Holding the original purchases fixed exposed the cost of positions left unsold. In two simulations, holding to settlement was profitable while attempting early exits lost money. |

These studies use historical data, often on overlapping dates. The [sample guide](library.md#kalshi-study-guide) distinguishes rolling forecasts, withheld quotes, repeated simulations and the original four-day strategy holdout.

## How I tested the ideas

I started with five-minute Polymarket contracts. Kalshi's recurring 15-minute markets gave me a longer common record of quotes, trades and official outcomes. Each YES contract in this Kalshi series behaves like a digital option. It pays one dollar if the closing Bitcoin reference average reaches or exceeds the opening target, however small the winning margin.

I built an [order book replay](methods.md#reconstructing-the-order-book) from **3.48 billion rows across 5,696 markets**. It matched an independent reference calculation at all 900 sampled points. That let me compare a forecast with the prices and sizes a buyer could actually see.

## Research notes

Two further studies explore [opening patterns](studies/opening.md) and [relative value across contracts](studies/relative-value.md). The [research library](library.md) links the seven Kalshi studies above to the original ten research directions, [88 comparisons and diagnostics](library.md#experiment-register), and [18 technical notes](library.md#research-notes).

[Read the earlier report (PDF, 48 pages)](pdf/bitcoin-strategy-research.pdf) · The PDF covers the original studies and technical notes. The seven additional studies are available on GitHub.

All strategy results are historical simulations. Several studies share dates. Manual trading observations motivated the hypotheses.
