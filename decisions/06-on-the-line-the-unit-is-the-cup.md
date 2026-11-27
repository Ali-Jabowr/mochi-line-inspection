# 06 · On the line the unit is the cup, judged in a fixed window by a trained classifier

**Status:** accepted, November 2026, after the first factory visit

## Context
The design started on a bench, with single units on a plain background. The first factory visit showed a different picture: mochi in **clear cups** on a chain in a **polished steel channel**, with strong glare and starch dust. The bench unit finder found the unit in 0 of about 2 900 line frames. The factory's most common fault turned out to be an **empty cup**, which nobody had listed before.

## Decision
- On the line the unit is **the cup**. The camera is fixed, and one rectangle on the chain is the inspection window.
- A small **ResNet-18 classifier** labels each frame of that window as full, empty or no cup. A run of cup frames becomes one pass, one verdict per cup.
- The mochi is cut out of its cup by **GrabCut seeded by geometry only**, so an off-colour patch stays inside the cut-out instead of being cut away.
- Hand-tuned approaches tried on the way were kept only as fallbacks or guards. Finding the cup rim by its outline was proven only on drawn test frames. Judging by colour warmth separated full from empty, but it does not extend to other defects.

## Options turned down
- **A trained object detector to find the cup:** planned at one point, then set aside. The cups always pass through the same place, so a classifier on one fixed window needs no box labelling.
- **Keeping the bench unit finder:** it measurably did not work on the line.

## Consequences
- The empty-cup check reached 87 of 87 on held-out footage.
- If the camera is moved, the window must be set again. A remount is a setup step, not something the system notices by itself.
