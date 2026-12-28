[Research map](../README.md#research-map) · [Jump](jump.md) · [Favorite](favorite.md)

# Jump and Favorite | What survived the next sample?

**Favorite kept about 55% of its pre-fee gain.** Testing Jump alongside it on the same four days helped isolate a different challenge. Jump lost even before fees. We fixed both candidates before scoring them. The [cost breakdown](../costs.md) separates these results from the earlier exploratory studies.

## Which evidence was new?

| Period in 2026, UTC | How the sample was used | Interpretation |
| --- | --- | --- |
| Oct 2 – Dec 10 | Exploration, screening and subsequent diagnosis | Multiple research decisions used this period. Some studies used shorter subsets. |
| Dec 11–14 | Both primary specifications fixed before scoring | Previously unused dates for this comparison. Four historical days, with simulated fills. |
| Oct 23 – Dec 14 | Further comparisons over 53 days | Includes those four days. A variation designed after seeing them has no fresh test on them. |
| Dec 16–21 | Separate follow-up on Favorite risk | New question and comparison. Keep the results separate from the original four-day test. |

The historical dates had already elapsed when the four-day evaluation was specified. No live order records are part of the comparison.

## Compare the same four days

The sample covered **384 markets**. Official volume reconciled across the sample, and all 768 reference checks matched. The inputs still contained snapshots without exchange timestamps. Data checks reduce uncertainty about the archive while leaving simulated fills uncertain.

| Historical simulation | Jump | Favorite |
| --- | ---: | ---: |
| Eligible attempts under each frozen specification | 15 | 246 |
| Simulated fills | 7 | 233 |
| Unfilled attempts | 8 | 13 |
| Winning settlements among fills | 4 | 229 |
| Losing settlements among fills | 3 | 4 |
| Result at simulated prices before fees | Negative | Positive |
| Aggregate result after fees | Negative | Slightly positive |
| Sensitivity | Removing the largest loss would change the sign | One additional loss would change the sign |

These are separate hypothetical portfolios. Their win rates are not directly comparable because the prices paid and the size of the remaining payoff differ. Removing a loss is a diagnostic only. All losses remain in the reported results.

## Did one strategy hedge the other?

Only four contracts had simulated fills in both studies. The two positions agreed on direction in three. In the remaining case the opposite exposure reduced a loss. Counting that offset and an equivalent reduction of the original exposure as two separate benefits would double count the same protection.

Four overlaps cannot establish dependable diversification. There is also too little data to estimate a long-run correlation from four daily observations.

## What the next six days tested

A separate study covered 568 listed contracts. It compared holding the original Favorite position, reducing exposure, and adding an opposite position after reducing exposure. Within each comparison the starting portfolio was the same. A position remained in the denominator even if the alternative could not act.

- **Reducing exposure** improved the aggregate result for one variant across the timing assumptions tested. At the reference comparison, three days improved, two worsened and one was unchanged.
- **Adding opposite exposure** produced a small further improvement in one comparison. Only six distinct contracts contributed across the timing assumptions. Another variation changed sign.
- **The whole portfolio** lost money under every tested alternative in this follow-up. Smaller losses alone do not establish a profitable strategy.

## What the comparison uncovered

For Jump, eight of 15 attempts never became positions. Which observations disappeared matters because a fast price change could prevent a purchase. For Favorite, 233 of 246 attempts filled. Once those positions were acquired, the key question was how much the few losers cost relative to the many winners.

A low fill rate alone cannot explain Jump’s loss. A high fill rate alone cannot explain Favorite’s gain. A useful follow-up would measure price changes on the missed attempts for Jump and the cost of rare reversals for Favorite.

## What would change the conclusion?

For Jump, the critical evidence would be a positive result across enough new, independently observed events to withstand missed opportunities and delayed data. For Favorite, a larger sample of reversals is central. The test would need to show that any protection still helps after including the eventual winners it gives up.

[Jump experiments](jump-tests.md) · [Favorite experiments](favorite-tests.md) · [Related holdout on Polymarket](../notes/holdout-evaluation.md)
