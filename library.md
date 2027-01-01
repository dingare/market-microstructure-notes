# Research library

[Overview](README.md) · [Seven Kalshi studies](#kalshi-study-guide) · [Experiment register](#experiment-register) · [Technical notes](#research-notes) · [Data checks](methods.md)

## Kalshi study guide

The new studies connect the market forecasts to the strategy tests. The dates below are in 2026. Repeated observations of one payout share an outcome. A historical replay can respect time ordering even when the research question was suggested by those same dates.

| Study | Unit of observation | Which comparison can it support? |
| --- | --- | --- |
| [Volatility across horizons](studies/volatility-horizons.md) | 21,419 underlying paths on 236 scored dates, six observations per path | Compare two risk targets with the same paths and daily fits. Scheduled intervals include times without a listed market. |
| [Implied versus realized volatility](studies/implied-volatility.md) | 16,521 usable scheduled observations, plus separate shock and forward samples | Separate current quote inversion from conditional repricing and forward prediction. |
| [Matched paths and neighboring strikes](studies/path-and-strike.md) | 2,597 matched pairs, then a separate four-date quote study at 96 expiries | Hold out the central contract's book for interpolation. The neighboring prices are simultaneous. |
| [Settlement and tail calibration](studies/settlement-calibration.md) | Three forecasts per contract on 5,032 markets, plus a separate 16,712-quote comparison | Score official outcomes and isolate the remaining gap to the market. Recalibration was a follow-up hypothesis. |
| [Continuation and reversal after jumps](studies/post-jump.md) | 70-day reaction study and a separate 53-day warning replay | Track all eligible attempts and distinguish a directional hit from one early enough to act on. |
| [Adverse selection](studies/adverse-selection.md) | 49 earlier dates and four later dates, two overlapping candidates | Compare prices on the same purchases, then compare settlement risk across different sets of purchases. |
| [Entry and exit robustness](studies/exit-robustness.md) | Three separate 53-day replay comparisons | Separate arrival assumptions, incomplete exits and re-entry. Compare policies on the same purchases where possible. |

**Which evidence was held out?** The [original four-day comparison](studies/validation.md#which-evidence-was-new) scored two fixed strategy candidates on Dec 11–14. Those dates were subsequently reused. The follow-up studies above have no independent strategy holdout. The [48-page PDF](pdf/bitcoin-strategy-research.pdf) preserves the earlier edition. The seven linked studies are available here on GitHub.

## Research map

| Research direction | Depth of evidence | Main finding |
| --- | --- | --- |
| **[Jump](studies/jump.md)** · Can a BTC shock be traded? | Fixed specification, four new days | 183 of 184 usable quote pairs moved with the shock. The seven simulated fills lost in aggregate. |
| **[Favorite](studies/favorite.md)** · Is the likely outcome underpriced? | Fixed specification, four new days | 229 of 233 won. The simulation retained 55.2% of its pre-fee gain, with a margin smaller than one additional loss. |
| [Protection and reversals](studies/validation.md#what-the-next-six-days-tested) | Later six-day comparison | Exiting reduced losses in one comparison. The full portfolio still lost money. |
| [Digital-option forecasts](studies/other-hypotheses.md#forecast-quality) | Rolling forecasts and paired inference | The market midpoint had the lowest Brier score across 4,999 matched contracts. |
| [Opening behavior](studies/opening.md) | Timing and selection stress tests | Holding to settlement was positive on the exploratory sample. The ranking changed across periods. |
| [Order book and relative value](studies/relative-value.md) | Historical replay | Four apparent two-contract opportunities yielded no complete pair at the observed terms. |
| [Polymarket continuation](studies/continuation.md) | Separate validation and final test | The change in price direction explained the reversal better than a change in measured costs. |
| [Polymarket alternatives](studies/polymarket.md#other-experiments) | Training sensitivity studies | A 32-scenario study and a separate 40-scenario study found no positive case. |
| [Liquidity and data engineering](methods.md#reconstructing-the-order-book) | Full-sample audit and reference checks | Reconstructed 5.1 million book states and matched the reference at 900 of 900 sampled points. |
| [Independent venue confirmation](notes/evidence-limits.md) | Designed, blocked by coverage | No verified overlapping observations. The question remains open. |

Depth describes the strongest check completed in each direction. A test on new dates applies only to the specification frozen for that test. Most later variations share historical data.

## Experiment register

The four registers contain **88 comparisons and diagnostics** across Jump (25), Favorite (27), other Kalshi hypotheses (20) and Polymarket (16). Several rows summarize related variants. Many reuse the same observations, so the total describes research coverage. It cannot be treated as a count of independent trials.

| Research question | Where to look |
| --- | --- |
| How quickly did quotes change, and did a jump leave anything to capture? | [Jump experiments](studies/jump-tests.md) |
| Did higher accuracy, better fills or protection improve the full result? | [Favorite experiments](studies/favorite-tests.md) |
| Did either idea hold up on previously unused dates? | [Shared validation and later risk tests](studies/validation.md) |
| What else did we try on Kalshi? | [Opening behavior, forecast extensions, cross-market and book studies](studies/other-hypotheses.md) |
| What carried over from the earlier venue? | [Polymarket experiments and rejected hypotheses](studies/polymarket.md) |
| What work supports these conclusions? | [Research notes](#research-notes) · [Data and arithmetic checks](methods.md#reconstructing-the-order-book) |

The public studies report aggregate evidence and limitations. They omit the working models, signal definitions, selected settings and order logic. A reader can check the published arithmetic without reconstructing a trading system.

## Research notes

These 18 notes cover Kalshi and Polymarket studies. Each note describes a question, the evidence and the limits of the conclusion. Several notes examine the same sample from different angles. Counts across studies overlap.

### Forecast evaluation and statistical inference

| Research note | Main finding |
| --- | --- |
| [Did more information improve the forecast?](notes/forecast-comparison.md) | A paired comparison on 4,999 contracts found no consistent reduction in forecast error. |
| [Could one unusual day explain the result?](notes/paired-inference.md) | Leaving out each date preserved the sign of the estimate, but the confidence interval included zero. |
| [How often did a 95% interval contain the outcome?](notes/interval-coverage.md) | Nominal 95% intervals covered the outcome in 77.94% of 3,405 forecasts. All four days fell short. |
| [How much does searching change the evidence?](notes/search-selection.md) | One candidate reached the benchmark in 3.23% of resamples. Allowing any of 16 to reach it raised that figure to 47.26%. |
| [Did the ranking hold up on later dates?](notes/rank-stability.md) | Across 541 alternatives, the rank correlation between consecutive historical periods was −0.049. |

### Liquidity and market microstructure

| Research note | Main finding |
| --- | --- |
| [Which seconds disappear from a spread estimate?](notes/quote-coverage.md) | The final minute represented 6.7% of observations and 62.6% of the seconds excluded from spread estimates. |
| [How much size sat behind the tighter spread?](notes/displayed-depth.md) | Near expiry, typical size at the best quote fell 89.3% even as depth across nearby levels rose 17.1%. |
| [Were the busiest hours also the deepest?](notes/volume-and-depth.md) | Among four documented hourly groups, the group with the most turnover had 31.2% less typical depth than the deepest group. |
| [What would establish that one market led another?](notes/evidence-limits.md) | An independent cross-venue check had no verified overlap. Reporting 0% agreement would have been misleading. |

### Data engineering and reconciliation

| Research note | Main finding |
| --- | --- |
| [What does a perfect replay check actually prove?](notes/order-book-replay.md) | The optimized and reference reconstructions agreed at 900 of 900 sampled points. The full audit still found inconsistencies in 52 markets. |
| [How can a 0.213% gap coexist with thousands of discrepancies?](notes/volume-reconciliation.md) | Only 1,321 of 5,696 markets matched official volume exactly. A separate 664-market sample matched throughout. |
| [Can a daily data pipeline pass checks and still have missing timestamps?](notes/daily-ingestion.md) | A 96-market refresh reconciled every market and passed six regression tests. Exchange times were absent on 534 snapshots. |
| [How many hours are in seven daily downloads?](notes/reference-continuity.md) | Seven overlapping daily extracts contained 175 hourly references but only 169 unique hours. |
| [What if the final quote gives the wrong outcome?](notes/outcome-labels.md) | Official records filled 1,495 missing labels and identified 24 disagreements across 17,986 markets. |
| [Does a missing trade record mean no trading occurred?](notes/feed-coverage.md) | An eight-day sample had order books for all 2,304 markets. The two activity feeds covered different counts. |

### Research audits and validation

| Research note | Main finding |
| --- | --- |
| [Can a historical record contain a value from the future?](notes/timestamp-audit.md) | A review of 22 public source files found two ways a completed observation could appear too early. |
| [How many independent tests are in 32 scenarios?](notes/scenario-dependence.md) | All 32 corrected scenarios were negative. They shared the same four training days. |
| [What happened on held-out dates?](notes/holdout-evaluation.md) | A fixed historical specification moved from a positive training result to negative results in both later samples. |
