# Why did cheaper fills lose more often?

[Kalshi research](../README.md#kalshi-research) · [Favorite](favorite.md) · [Entry and exit tests](exit-robustness.md)

Paying less helps on the same contract. Yet a falling ask can also reflect information that makes the contract less likely to pay. **The two effects appeared together in simulated purchases of favorites.** I used separate comparisons to measure them.

## First compare the contracts that filled

A cheaper fill means the ask fell between observation and simulated arrival. Other fills had an unchanged or higher ask. I compared how often the purchased side subsequently lost at settlement.

| Historical sample | Losses on cheaper fills | Losses on other fills | Difference in loss rates |
| --- | ---: | ---: | ---: |
| Original candidate · earlier 49 dates | 25 / 666 (3.75%) | 32 / 2,326 (1.38%) | +2.38 pp |
| Alternative candidate · earlier 49 dates | 34 / 703 (4.84%) | 37 / 1,694 (2.18%) | +2.65 pp |
| Original candidate · later four dates | 1 / 55 (1.82%) | 3 / 178 (1.69%) | +0.13 pp |
| Alternative candidate · later four dates | 0 / 68 (0.00%) | 4 / 125 (3.20%) | −3.20 pp |

Differences use unrounded rates, in percentage points. For the first two rows, paired 95% intervals from resampling blocks of dates were +1.04 to +3.75 and +1.01 to +4.32 points. Both candidates share many purchases. The four-day rows have too few losses for a stable estimate.

## Hold the purchased contracts fixed

For the 703 cheaper purchases in the earlier alternative sample, I kept the same contracts and outcomes, then substituted the initial ask and recomputed fees. Receiving the lower price reduced the aggregate simulated loss by **about 29%** relative to paying the initial ask. The group still lost money.

The first comparison measures how settlement risk differs across the groups. The second measures the value of a lower price for the same group. Neither establishes that a falling quote caused a loss or that the old price was still available.

## Can we identify adverse selection before the purchase?

A rolling study on 35 earlier scoring dates used only preceding days for fitting. I scored two separate outcomes. The first asks whether an attempt will obtain a lower price. The second asks whether a completed purchase will lose at settlement. AUC measures ranking quality, with 0.5 corresponding to chance.

| Candidate | Lower-price AUC, baseline → expanded | Settlement-loss AUC, baseline → expanded |
| --- | ---: | ---: |
| Original | 0.617 → 0.709 | 0.696 → 0.678 |
| Alternative | 0.596 → 0.696 | 0.675 → 0.682 |

The richer information consistently helped identify purchases likely to get a lower price. Its value for ranking settlement losses was much less clear. This is a separate rolling comparison from the [earlier Favorite prediction study](favorite.md#4-can-a-better-price-solve-the-problem).

## What would avoiding those purchases cost?

I held the recheck delay fixed and compared two simulated decisions on the same initial opportunities. More selective participation avoided 24 losses but gave up 588 purchases that paid out for the original candidate on earlier dates. Its aggregate advantage had a paired interval spanning zero. In the later four days the same comparison gave up 51 purchases that paid out to avoid one loss, reducing the net result.

**Research decision.** Score the value of all opportunities, including the winners forgone. Both periods had already been examined when I ran this diagnostic. The later dates supply a sensitivity check for adverse selection, separate from the [original holdout](validation.md).
