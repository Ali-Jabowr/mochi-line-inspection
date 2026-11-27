# 02 · Find the unit first, then judge a fixed-size window masked to it

**Status:** accepted, September 2026

## Context
Units arrive in slightly different places. The background has dust, glare and steel. Given the whole frame, an anomaly model treats position changes and background dirt as anomalies.

## Decision
1. The Inspector finds the unit first. If there is no unit, or it is not wholly in view, that is a fault and not a verdict.
2. The unit is moved to the centre of a **fixed-size** window. It is never rescaled on its own, so size differences stay visible.
3. The anomaly map is **masked to the unit**, with a small margin, before its maximum is taken. Background pixels cannot raise an alarm.
4. A unit is rejected if any check fails, and the verdict carries every check's result.

## Options turned down
- **The full frame to the model:** position and background become false alarms.
- **Crop each unit to its own box and resize:** this erases size and changes texture scale from unit to unit.
- **No mask:** simpler, and a steady source of false alarms from dust.

## Consequences
- Everything downstream trusts the unit finder. A bad cut-out must end in "no decision" (03).
- A foreign object *next to* the unit is ignored by design. That is a stated limit, not a bug. The camera is no substitute for metal detection or X-ray.
