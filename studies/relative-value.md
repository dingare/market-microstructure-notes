# Relative value | Could we buy both sides of an apparent bargain?

[Research map](../README.md#research-map) · [Pricing with neighboring strikes](path-and-strike.md) · [Order book studies](other-hypotheses.md#order-book-and-relative-value)

Related contracts offered another way to look for an edge. Could their combined payout exceed the purchase cost regardless of the winner? **Four pairs appeared cheap enough after fees. None could be bought together at those terms in replay.**

## Why look across contracts?

A directional strategy depends on predicting Bitcoin. A relative-value strategy asks whether the prices of related claims are consistent with what they pay together. If the combined minimum payout exceeds the apparent cost, the first calculation can look attractive even when we have no view on Bitcoin.

That calculation assumes the two purchases can actually be completed. A price displayed for one contract and another price displayed for a related contract describe a possible portfolio. A buyer who acquires only one of them has a different exposure.

## Three different counts

| Question | Observed result |
| --- | --- |
| How broad was the search? | 96 expiry groups across four dates |
| How many apparent opportunities remained after the initial fee check? | Four |
| How many complete pairs did replay support at those terms? | Zero |

An expiry group can contain multiple comparisons. Dividing four by 96 would mix opportunities with groups. The meaningful completion count here is zero out of four apparent opportunities. That sample is too small to estimate a general fill probability.

In one replay, three attempts acquired only one leg and one acquired neither. That left three directional exposures where the original calculation assumed a complete pair. The unmatched positions lost in aggregate. Explicit fees had already been allowed for in the initial check. The missing second purchase broke the argument for a guaranteed gain.

## What if the combined payout is uncertain?

A separate study relaxed the economic question. Could a pair with a variable payoff have a favorable average result? Seven pairs completed in one comparison. A single outcome contributed more than the entire net gain, which means the remaining six combined were negative.

The first test failed at completing the pair. The second produced complete pairs but too little evidence about their payoff distribution. Merging them into one success rate would obscure both problems.

## Decision

Keep three quantities separate in future reporting. Count opportunities that pass a price check, complete portfolios supported by the data, and the contribution of each completed outcome to the result. The same distinction between an observed quote and a plausible purchase drives the [Jump study](jump.md).

[See comparisons K19 and K20](other-hypotheses.md#order-book-and-relative-value)
