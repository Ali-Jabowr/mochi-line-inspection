# 04 · When storage fails, the verdict wins

**Status:** accepted, September 2026

## Context
Every verdict is stored with its image so a batch can be traced later. A disk can fill up or disappear. The line cannot stop because a disk did.

## Decision
1. The operator always gets the verdict on time. The storage writer runs behind a queue and never blocks the pipeline.
2. Rows (about 400 bytes each) wait in memory and are written when storage returns.
3. Images are encoded before queuing. Past a high-water mark they are **shed**, good-unit images first, and each shed image leaves its row marked as shed.
4. Nothing is lost silently. A STORAGE warning stays on screen for the whole outage, and the held and shed counts go into the run record.

## Options turned down
- **Block until the disk returns:** this keeps the archive complete and stops the line.
- **Drop whole records past a limit:** this erases the traceability the archive exists for.
- **Spill to a second disk:** on a single-disk edge box it fails in the same event.

## Consequences
- An outage costs pictures, never verdicts or records.
- The evidence database is append-only, enforced by triggers, so records cannot be edited after the fact.
