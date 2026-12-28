# Which strategies can make money in Bitcoin prediction markets?

[Strategy studies](#research-map) · [Cost breakdown](costs.md) · [Research library](library.md) · [Full report (PDF, 48 pages)](pdf/bitcoin-strategy-research.pdf)

Trading Bitcoin contracts by hand gave me three ideas to test. When Bitcoin jumped, the contract sometimes seemed slow to react. By the time I tried to buy, the quote had often moved. Could I still catch the next move? And when one side looked almost certain to win, did its price leave enough room for the occasional upset?

I turned those observations and [prior research](references.md) into three strategy studies on Kalshi and Polymarket. **Favorite showed the most promise on new dates.** It won 229 of 233 simulated positions and finished ahead after fees. One additional reversal would have erased that gain, making the frequency of upsets the key question for a longer test.

## Research map

| Strategy | Where an edge could come from | What the research uncovered |
| --- | --- | --- |
| [Favorite](studies/favorite.md) | Buyers may pay a premium for a comeback, leaving the likely winner underpriced. | Favorite retained 55.2% of its pre-fee gain over four held-out days. A separate study showed how to distinguish cheaper purchases from safer ones. |
| [Jump](studies/jump.md) | A sharp BTC move may leave an old quote available or trigger an overreaction. | In replay, the median move before arrival was ten times larger on observable misses than on fills. This helped explain why the biggest moves were hardest to capture. |
| [Continuation](studies/continuation.md) | When traders react in stages, one price move may predict another. | A profitable training result reversed on four held-out days. The directional advantage faded while measured costs stayed similar. |

[Compare the three strategies after costs](costs.md) · [See Jump and Favorite on the same 384 markets](studies/validation.md)

## How I tested the ideas

I started with five-minute Polymarket contracts. Kalshi's recurring 15-minute markets gave me a longer common record of quotes, trades and official outcomes. Each YES contract in this Kalshi series behaves like a digital option. It pays one dollar if the closing Bitcoin reference average reaches or exceeds the opening target, however small the winning margin.

I built an [order book replay](methods.md#reconstructing-the-order-book) from **3.48 billion rows across 5,696 markets**. It matched an independent reference calculation at all 900 sampled points. That let me compare a forecast with the prices and sizes a buyer could actually see.

## Research notes

Two further studies explore [opening patterns](studies/opening.md) and [relative value across contracts](studies/relative-value.md). The [research library](library.md) covers 10 directions, 88 comparisons and diagnostics, and 18 technical notes.

All strategy results are historical simulations. Several studies share dates. Manual trading observations motivated the hypotheses.
