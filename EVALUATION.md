# How the results were measured

A vision model on a factory line is easy to make look good. You can tune on the test footage, pick the threshold that gives the best number, count every unclear case as a catch, or treat three looks at one unit as three independent samples.
This page lists the rules used to avoid each of those, and the one place where they were not fully met.

## 1. Footage split by role, before anything was trained

Every recording got exactly one role, written to a file and fixed by hash before training:

| Role | Used for | Recordings |
| --- | --- | --- |
| Train | learning what a good unit and an empty cup look like | 2 |
| Calibrate | setting thresholds and limits, on good units only | 2 |
| Development | trying decision rules on defects (batch 1) | 3 |
| Test | scored once, at the end | good: 2 recordings · defects: batch 2 (3 recordings) |

The split is by **recording**, not by frame. Neighbouring frames of one recording are almost identical, so a frame-level split would leak the answer into the test set.

## 2. The defect test was pre-registered

Before the single test run, one document fixed:

- the exact code commit and the SHA-256 hash of every input: model weights, limits, labels and the split;
- the decision rule;
- the primary numbers to report and how their bounds are computed;
- the claims we would make, and the threshold each claim needs ("a false-alarm claim only if the upper bound is ≤ 8%");
- our prediction of the result.

The run happened once. A bug fixed afterwards would appear beside the original result, labelled as a rescore, never in its place.

## 3. Confidence bounds, counted on units

Each count comes with a one-sided 95% **Clopper–Pearson** bound. That is the exact binomial interval. The usual normal approximation is wrong at these sample sizes, and wrong in the direction that flatters the result.

Each defect unit was shown three times. Those three passes are not independent: a unit that is hard to see is hard on every pass.
So the defect bound uses **33 units, not 99 passes**. That gives 0.54 instead of a falsely tight 0.61.

## 4. "No decision" is never a catch

When the system cannot cut the unit cleanly out of the frame, it answers **НЕТ РЕШЕНИЯ** ("no decision") and the operator checks the unit by hand.
The station is built to fail to "no decision", never to "pass".
In the report these cases have their own row. They count against the system as false alarms on good units, and they **do not** count for it as catches on defects.

## 5. Decision rules were chosen on development data only

Batch 1 of the defects was set aside for development. Three independent reviewers (an evaluator, a metrologist and an ML engineer) analysed it in two rounds and signed one written agreement, with two dissents on record.

What they found changed the design:

- **The batch-1 defects were confounded with light.** They had been recorded on a stand that had sagged and in darker conditions. Brightness alone separated defects from good units almost perfectly (AUC 0.92–0.98).
- So checks for colour spread, colour shift and shape extremes, which looked strong on batch 1, were measuring **the light, not the defect**. Within a single recording they had almost no signal.
- **PatchCore kept its signal** inside a single recording. It became the only check allowed to hold a unit. The others are still computed and shown as indicative rows.

Rejected, with reasons in the agreement:

- a learned combiner of all checks (its labels were confounded with light);
- any limit picked by the catch it produces (selection bias);
- the median over frames (built and tested, no gain);
- light correction and a rim-centred cut-out (unproven on real frames).

The two dissents were declined because their gain was inside the noise floor, and because they would have been chosen after some test scores were seen:
- a looser PatchCore limit;
- adding a rim-scaled size check to the decision.

## 6. The PatchCore limit was a rule, not a choice

The limit is the second-largest score among 160 good calibration units. That rule was fixed the day before the test, before any test scores existed. Under that rule, about 1.2% of good units would be expected to exceed it.

## 7. Where the rules were not fully met

An earlier report had already shown batch-2 PatchCore scores for the colour-defect units, under the same limit rule. So the colour half of the defect test was not fully blind.
The shape-defect scores and the final decision rule had not been seen.
This is stated next to the result, not hidden.

## What would make the numbers stronger

- Several sessions on different days, with a fixed white reference in the frame to measure light drift.
- About 400 good calibration units instead of 160.
- Good units recorded inside the defect recordings, so development data is not confounded again.
- A side or angled camera for shape, and a real-world scale toward millimetres.
- More empty cups in the test. The bound is limited by the count, not by the model.
