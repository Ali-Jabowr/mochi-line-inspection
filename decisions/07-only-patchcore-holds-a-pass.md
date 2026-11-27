# 07 · After the factory data: only PatchCore holds a unit, and bounds count units

**Status:** accepted, November 2026, before the single defect test run

## Context
After the second factory visit, the first batch of defect recordings was set aside for development. On that batch every check looked strong: colour spread, colour shift, shape extremes and PatchCore. Three independent reviewers (an evaluator, a metrologist and an ML engineer) analysed it separately and found:
- the batch-1 defects were recorded on a stand that had sagged and in darker light, and brightness alone separated defects from good units almost perfectly (AUC 0.92–0.98);
- within a single recording, where light and stand were the same, only PatchCore and unit area kept a signal; the colour checks were measuring the light;
- most of the "defects held" on batch 1 were units the system could not cut out, not real catches.

## Decision
1. **Only PatchCore, a missing cut-out or an empty cup can hold a unit.** The other checks are still computed and shown as indicative rows.
2. **A unit with no clean cut-out is held as "no decision" and never counted as a catch.**
3. **Confidence bounds count units, not passes.** Each defect unit was shown three times, and those passes are correlated.
4. **The PatchCore limit is the rule fixed the day before**, the second-largest score of 160 good calibration units, not a value chosen by looking at what it catches.
5. All of this was written into a pre-registration with the hashes of every input before the one test run.

## Options turned down
- A learned combiner of all checks: its labels were confounded with light.
- A looser PatchCore limit (the metrologist's dissent): its gain was inside the noise floor, and it would have been chosen after some scores were seen.
- Adding rim-scaled size to the decision (the ML engineer's dissent): unproven on real frames and below the noise floor.
- Median over frames, light correction, a rim-centred cut-out: tested or unproven, with no gain.

## Consequences
- Held-out result: 69 of 99 defect passes held (bound 0.54 on 33 units), 12 of 366 good units held (bound 0.053). Both pre-registered claims held.
- Colour checks return only once a fixed white reference in the frame can correct for light.
