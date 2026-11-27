# Results

Measured on a working food line: mochi in clear plastic cups on a moving chain, one camera above, recorded during a two-day factory visit in November 2026.
All numbers come from footage that was **held out**: no model, limit or rule was tuned on it.
They are *indicative*. This was one afternoon, one product colour (pink) and one camera setting, not a long-term production trial.

## Headline

| What | Result | 95% confidence bound | Rule set before the run | Met |
| --- | --- | --- | --- | --- |
| Empty cups caught | **87 of 87** | at least 96.6% | — | — |
| Full cups wrongly flagged as empty | **0 of 361** | at most 0.8% | — | — |
| Defective units' passes held for the operator | **69 of 99 (70%)** | at least 54% (counted on 33 units) | report as measured | — |
| Good units held for any reason | **12 of 366 (3.3%)** | at most 5.3% | false-alarm claim if the bound is ≤ 8% | yes |
| Detection claim: catch bound above false-alarm bound | 0.54 > 0.053 | | | yes |

In plain words: the station catches every empty cup we showed it. It holds a defective mochi about 7 times in 10 and a good one about 3 times in 100.

## The two checks

**Empty cup** is the factory's most common fault. A small trained model judges each cup as it passes a fixed window on the chain.
It was trained on two recordings, given its threshold on two others, and tested once on two more that it had never seen.

**Defects** (dents, squashed shapes, off-colour patches) are judged by PatchCore, an anomaly-detection model trained **only on good units**.
It learns what normal looks like and flags whatever is far from it, so it needs no examples of every possible defect.
The defect units were 33 rejects and hand-damaged mochi. Each was sent past the camera three times among good units, 99 passes in all.

## Detail on defects

| | Colour defects (18 units) | Shape defects (15 units) | All (33 units) |
| --- | --- | --- | --- |
| Passes held by PatchCore | 35 of 54 | 34 of 45 | 69 of 99 |
| Lower bound, counted on units | 0.39 | 0.49 | 0.54 |
| Units held on at least 1 of 3 passes | | | 31 of 33 |
| Units held on all 3 passes | | | 13 of 33 |

Of the other 30 defect passes, 21 were held with **"no decision"** because the system could not cut the unit out cleanly. These are still sent to the operator, but they are **not** counted as catches.
The remaining 9 passed.

Of the 12 good units held, PatchCore flagged 5 and 7 were "no decision". The empty-cup model flagged none of them.

At the line's own defect rate of about 2%, roughly 3 in 10 held units would be real defects. That is acceptable for an operator alert, but not for automatic rejection, and the system was designed as an alert from the start.

## What the prediction got wrong

Before the run we wrote down what we expected:

- **False alarms 2–5%.** Right: 3.3%.
- **Catch of 35–68% of cleanly cut passes.** Wrong, it was better: 69 of 78, 88%.
- **Shape defects caught less often than colour defects.** Wrong, it was the opposite: shape 34/45, colour 35/54.

We report the misses as well as the hits. That is the point of writing the prediction down first.

## Limits of these numbers

1. **One afternoon, one line, pink mochi only.** Nothing is measured yet about drift across days, batches or light.
2. **The defects were made or picked by hand.** They are rejects and hand-damaged units, not a random sample of production faults. Some units have two kinds of defect, so the per-kind rows are approximate.
3. **The defect test was not fully blind.** An earlier report showed some of the same colour-defect scores under the same limit rule. The shape-defect scores and the final decision rule had not been seen.
4. **A top camera sees outline and shading only.** A dent that keeps the outline is best effort. No millimetres are measured.
5. **The empty-cup test had 87 empty cups.** With zero misses that proves "at least 96.6%". Proving a higher floor needs more empty cups, not a better model.

How the test was set up and why the bounds are counted this way: [EVALUATION.md](EVALUATION.md).
