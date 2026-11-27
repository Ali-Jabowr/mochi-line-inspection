# Decisions

Each record follows the usual short form: the context, the decision, the options turned down and what it costs.
They are rewritten for a public reader from the project's private decision log, which has more than thirty entries. These are the ones that shaped the system most.

| # | Decision |
| --- | --- |
| [01](01-anomaly-detection-trained-on-good-units.md) | Judge appearance with anomaly detection trained on good units only |
| [02](02-find-the-unit-then-judge-a-fixed-window.md) | Find the unit first, then judge a fixed-size window masked to it |
| [03](03-fail-to-no-decision.md) | Fail to "no decision", never to "pass"; advise, never reject |
| [04](04-storage-failure-the-verdict-wins.md) | When storage fails, the verdict wins |
| [05](05-offline-and-hashed.md) | The station runs offline, on hashed and pinned models only |
| [06](06-on-the-line-the-unit-is-the-cup.md) | On the line the unit is the cup, judged in a fixed window by a trained classifier |
| [07](07-only-patchcore-holds-a-pass.md) | After the factory data: only PatchCore holds a unit, and bounds count units |
| [08](08-size-and-shape-measured-in-code.md) | Size and shape measured in code beside PatchCore, later demoted |
