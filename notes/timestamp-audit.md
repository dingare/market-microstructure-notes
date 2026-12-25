[Research notes](../README.md#research-notes) · Research audits and validation

# Can a historical record contain a value from the future?

**A timestamp may describe when an interval begins, while the stored value becomes known only when the interval ends.** A read-only review of an external historical research project found this issue in two separate data paths.

## A small example

Imagine a one-minute observation labeled 12:00:00. Its final value reflects the entire minute. A query at 12:00:30 that joins on the latest label can return the final value from a period still in progress.

| Time | What the research record can establish |
| --- | --- |
| 12:00:00 | The interval begins. |
| 12:00:30 | The interval is still open. |
| 12:01:00 | The interval has ended. Delivery may occur later. |

The example uses illustrative times. Moving the lookup back slightly still leaves it inside the same interval.

## The audit

One historical data path indexed a completed minute by its opening timestamp. Changing the future close changed an earlier input in the diagnostic example. A separate path indexed the completed value of a second at its start. Finer granularity shortened the exposure to future information without removing it.

The useful test is invariance. Freeze the data actually available at a chosen time. Change only later observations. Every input computed for the earlier time should stay the same.

## Limits

The review covered 22 source files and the repository structure. It did not execute the external project or reproduce its performance. The original dataset was unavailable, so the prevalence and aggregate effect of the defects remain unknown. The audit establishes a timing problem in specific historical joins. It cannot quantify the impact on reported results.

---

This note draws on a historical review of external public research code. The timing example is illustrative. No external performance claim was reproduced.

[All notes](../README.md#research-notes) · [Next → How many independent tests are in 32 scenarios?](scenario-dependence.md)
