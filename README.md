# Mochi line inspection

A camera above a food production line checks every mochi before it is packed. It flags empty cups and units that look wrong, and tells the operator which cup to pull.

Built for a real food producer's line and measured on footage from two factory visits. The test footage was held out, and the claims were written down before the test was run.

![Empty-cup check on held-out factory footage](media/empty-cup.gif)

*Real factory footage, test clip the model never saw. The white box is the inspection window. The banner shows the verdict for the cup that has just left the window: ГОДЕН = good, БРАК = reject (пустой стакан = empty cup). The bar at the bottom is the model's per-frame probability of "empty".*

## Results

| What | Result | 95% confidence bound |
| --- | --- | --- |
| Empty cups caught | **87 of 87** | at least 96.6% |
| Full cups wrongly flagged as empty | **0 of 361** | at most 0.8% |
| Defective units' passes held for the operator | **69 of 99 (70%)** | at least 54%, counted on 33 units |
| Good units held, any reason | **12 of 366 (3.3%)** | at most 5.3% |

The bounds are exact binomial (Clopper–Pearson) bounds. The defect bound is counted on units, not passes, because each unit was shown three times. Both claims written down before the run held, and the prediction that did not is reported too.
Full table, limits of the data and what the prediction got wrong: **[RESULTS.md](RESULTS.md)**. How the numbers were kept honest: **[EVALUATION.md](EVALUATION.md)**.

![PatchCore on held-out defect units](media/defects.gif)

*Real defect units from the held-out batch, in recording order (units D41–D59, third pass). Left: the camera's inspection window. Right: the mochi cut out of its cup with PatchCore's anomaly map (blue = normal, red = unusual). БРАК = held, with the score against the fixed limit 40.05. ГОДЕН = let through: D48 is a real miss. НЕТ РЕШЕНИЯ = the mochi could not be cut out, so the unit is held for a person but not counted as a catch. One good control unit appears among them.*

## How it works

```mermaid
flowchart LR
    CAM["Camera above the chain"] --> WIN["Fixed inspection window"]
    WIN --> CLS["Cup classifier<br/>full / empty / no cup"]
    CLS -->|empty| REJ["БРАК"]
    CLS -->|full| CUT["Cut the mochi out<br/>of its cup"]
    CUT -->|no clean cut-out| ND["НЕТ РЕШЕНИЯ"]
    CUT --> PC["PatchCore<br/>trained on good units only"]
    PC -->|above limit| REJ
    PC -->|below limit| OK["ГОДЕН"]
```

- **Empty cups:** a small ResNet-18 labels each frame of the window as full, empty or no cup, and a run of frames becomes one verdict per cup.
- **Defects:** PatchCore anomaly detection, trained only on good units, judges the mochi after it is cut out of its cup. Its anomaly map is masked to the mochi, so glare or crumbs beside it cannot raise an alarm.
- **Three answers, fail-safe:** ГОДЕН (good) only if every check ran and passed. Anything unclear becomes НЕТ РЕШЕНИЯ (no decision), never "good".
- **Advisory only:** the station tells an operator, and never removes a unit itself.
- **On-premises:** the station runs offline on hashed, pinned models and keeps an append-only record of every verdict with its image.

More: **[ARCHITECTURE.md](ARCHITECTURE.md)**, and the reasoning behind each choice in **[decisions/](decisions/README.md)**.

## What didn't work

- **Colour checks measured the light, not the defect.** On the first defect batch they looked strong. A closer look showed the defects had been recorded in darker light on a sagging stand, and brightness alone separated them. They were removed from the verdict before the test ([decision 07](decisions/07-only-patchcore-holds-a-pass.md)).
- **The bench unit finder found nothing on the real line**: 0 of about 2 900 frames, because of clear cups, polished steel and glare. The design was rebuilt around the cup ([decision 06](decisions/06-on-the-line-the-unit-is-the-cup.md)).
- **Shape from a top camera is limited.** Size and shape checks showed no reliable signal from above. A side camera is needed ([decision 08](decisions/08-size-and-shape-measured-in-code.md)).
- **The median over frames** was built and tested, and gave no gain.

## Stack and scale

Python 3.12 · PyTorch / torchvision · PatchCore (Anomalib, pinned) · OpenCV · SQLite · Tk.
About 22 000 lines of application code and 2 100 automated tests. Two factory visits, about 1 600 labelled cup passes.

## Status and next steps

The results are **indicative**: one afternoon, one product colour, one camera setting. The empty-cup and defect decisions run over recorded footage. Wiring them into the live station is the next build step.
After that: a side camera for shape, a white reference in the frame for light drift, more good units over several days, and a port to a small Intel box (ONNX → OpenVINO).

## How it was built

I designed the system, set the specifications and test rules, ran both factory visits, confirmed every label and made every decision. Most of the code was written by AI coding agents (Claude Code) working from those specifications, test-first, with an independent AI review of each plan. I reviewed and merged it.

## Source code

The source is private. It is available for review on request: contact me on [LinkedIn](https://www.linkedin.com/in/ali-jabour) and I can give temporary read access or walk through it on a call.
