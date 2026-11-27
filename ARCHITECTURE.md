# Architecture

One station sits above a moving chain of cups, before the packing zone. For every cup it gives the operator one of three answers:

| Answer | Meaning | Operator does |
| --- | --- | --- |
| **ГОДЕН** (good) | every configured check ran and passed | nothing |
| **БРАК** (reject) | a check found a fault: empty cup or anomalous unit | pulls the cup |
| **НЕТ РЕШЕНИЯ** (no decision) | a check could not run or could not see the unit | checks the cup by hand |

The station only advises. It never rejects a cup itself and is not wired to the line's controls. A person stays in the loop.

## The path of one cup

This is the decision path that produced the measured results. Today it runs over recorded footage, frame by frame and in order, as the line would deliver it. Wiring it into the live station shown under *Components* is the next build step.

```mermaid
flowchart LR
    CAM["Camera above the chain<br/>fixed exposure and gain"] --> WIN["Fixed window<br/>on the chain"]
    WIN --> CLS["Cup classifier<br/>full / empty / no cup<br/>per frame"]
    CLS --> PASS["Group frames<br/>into one pass per cup"]
    PASS -->|empty| REJ["БРАК"]
    PASS -->|full| CUT["Cut the mochi<br/>out of its cup"]
    CUT -->|no clean cut-out| NODEC["НЕТ РЕШЕНИЯ"]
    CUT --> PC["PatchCore anomaly score<br/>on a fixed-size window<br/>masked to the mochi"]
    PC -->|above limit| REJ
    PC -->|below limit| OK["ГОДЕН"]
    REJ --> OUT["Operator screen<br/>+ evidence store"]
    NODEC --> OUT
    OK --> OUT
```

1. **Fixed window.** The camera is mounted once, and one rectangle on the chain is the inspection zone. Everything outside it is ignored.
2. **Cup classifier.** A small ResNet-18 labels each frame of the window: full cup, empty cup or no cup. A run of cup frames becomes one *pass*, one verdict per cup.
3. **Empty cup → БРАК.** This is the most common fault on the line.
4. **Cut-out.** For a full cup, GrabCut separates the mochi from its cup. It is seeded by geometry only: a disc at the centre is surely mochi, beyond a set reach is surely background. That way a pale or dark patch on the mochi stays *inside* the cut-out instead of being cut away by a colour rule. If no clean cut-out is found, the answer is НЕТ РЕШЕНИЯ, not ГОДЕН.
5. **PatchCore.** The cut-out is placed, unscaled, in a fixed-size window. PatchCore compares each small patch of it with patches from good units only. Its anomaly map is masked to the mochi, so a crumb or glare next to it cannot raise an alarm. The highest score is compared with a limit set on good calibration units.

## Components

```mermaid
flowchart TB
    subgraph Station
        SRC["Frame source<br/>camera · recorded video · replay"] --> PIPE["Pipeline<br/>product-free core"]
        PIPE --> INSP["Inspector<br/>knows the product:<br/>find, cut out, judge"]
        INSP --> PIPE
        PIPE --> SCR["Operator screen"]
        PIPE --> SINK["Evidence sink<br/>queue, never blocks"]
        SINK --> DB[("SQLite<br/>append-only")]
        SINK --> FILES[("Images and<br/>heatmaps")]
    end
    BUNDLE["Model bundle<br/>weights + SHA-256 + provenance"] -.loaded and hash-checked at start.-> INSP
```

- **The pipeline knows nothing about mochi.** Everything product-specific lives in the Inspector, so a new product means a new Inspector, not a new station.
- **The same pipeline runs on a live camera, a recorded video or a folder of frames.** One frame-source interface hides which one it is, so the station is tested end to end without a camera.
- **The evidence store is append-only.** Every verdict is kept with its image, its heatmap and the model and limit that produced it, so any batch can be traced later. Database triggers refuse updates and deletes.
- **When storage fails, the verdict wins.** The operator still gets the answer on time. Rows wait in memory, and images are shed past a set limit (good-unit images first). A STORAGE warning stays on screen for the whole outage.

## Training and evaluation

```mermaid
flowchart LR
    REC["Recordings<br/>one role each"] --> SPLIT["Split file<br/>fixed by hash"]
    SPLIT -->|train| TRAIN["Train cup classifier<br/>and PatchCore"]
    SPLIT -->|calibrate| CAL["Set limits<br/>on good units only"]
    TRAIN --> FREEZE["Freeze<br/>commit + hashes of every input"]
    CAL --> FREEZE
    FREEZE --> RUN["One scoring run<br/>on test recordings"]
    SPLIT -->|test| RUN
    RUN --> REP["Report<br/>counts + exact binomial bounds"]
```

The freeze step refuses to run on a modified working tree. The false-alarm tool refuses held-out frames that could also be training data: it checks the time gap, the frame block and a pixel hash. How this keeps the numbers honest is in [EVALUATION.md](EVALUATION.md).

## Running offline

Setup is the only online step. Every package and pretrained weight is downloaded once, hashed and cached. The station then runs with networking off, and talks only to its own camera.
Each model bundle records the hash of its weights and of every training image. The station refuses a bundle whose hash does not match its configuration, and refuses any bundle trained on public benchmark data unless started in validation mode.

## Stack

Python 3.12 · PyTorch and torchvision (ResNet-18) · PatchCore from Anomalib, pinned, used at the model level with our own preprocessing · OpenCV, headless · SQLite · Tk and Pillow for the operator screen · trained on a laptop GPU with 4 GB.
The plan for the factory box is an Intel N100 running the models through ONNX and OpenVINO. That port is not done yet.

Scale: about 22 000 lines of application code and about 2 100 automated tests.

Why each of these choices was made: [decisions/](decisions/).
