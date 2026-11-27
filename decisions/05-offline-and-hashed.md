# 05 · The station runs offline, on hashed and pinned models only

**Status:** accepted, September 2026

## Context
Food-line images must not leave the building. A model that silently changes, through a library update or a re-downloaded backbone, makes every earlier measurement meaningless.

## Decision
- **Setup is online; running is offline.** Every package and pretrained weight is downloaded once, hashed and cached. The station runs with networking off and talks only to its camera. A test runs it with networking disabled.
- **The anomaly library is pinned to an exact version** and used at the model level only, with our own preprocessing, so its pipeline defaults cannot change our inputs.
- **The pretrained backbone is named by its full tag and checked by hash**, not by a generic name that could resolve to different weights later.
- **Every model is a bundle** that records the hash of its weights and of every training image. The station refuses a bundle whose hash differs from its configuration.
- **A model trained on public benchmark data is marked validation-only in code** and refused outside validation mode. A written rule alone is the kind of thing a tired person breaks once.

## Consequences
- Any result can be traced to an exact model and limit.
- Upgrading a library is a deliberate step with new measurements, never a side effect.
