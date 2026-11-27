# 08 · Size and shape measured in code beside PatchCore, later demoted

**Status:** accepted September 2026; demoted from the verdict in November 2026 by 07

## Context
Two of the four defect types asked for, shape deviation and size deviation, are properties of the whole unit. A patch-level anomaly model compares small patches and cannot see that a unit is 10% too small.

## Decision (September)
A deterministic geometry check runs beside PatchCore: area, axis ratio and solidity of the unit's outline, compared with limits taken from good units, in pixels. Millimetres wait until a real-world scale exists.

## What the factory data changed (November)
From a single top camera, axis ratio and solidity showed no signal within one recording, and area moved with the camera stand's height. Under 07 the geometry rows stay in the report as indicative and no longer hold a unit. Surprisingly, PatchCore caught shape defects *more* often than colour ones (34 of 45 passes against 35 of 54).

## Consequences
- Real shape measurement needs a side or angled camera for height, and a scale reference for millimetres. Both are planned and not built.
- Keeping the original record and adding a demotion, instead of rewriting history, is deliberate: the reasoning at each point stays readable.
