# 03 · Fail to "no decision", never to "pass"; advise, never reject

**Status:** accepted, September 2026

## Context
A vision system fails in many quiet ways: a blurred frame, a missing model file, a unit it cannot cut out, a check that throws an error. If any of these defaults to "good", a defect reaches the customer and nobody knows.

## Decision
- There are three answers: **ГОДЕН** (good), **БРАК** (reject), **НЕТ РЕШЕНИЯ** (no decision).
- A unit is ГОДЕН only if **every configured check ran and passed**. Any error, missing input or unclear cut-out gives НЕТ РЕШЕНИЯ.
- An empty list of checks is refused twice, when the configuration is loaded and again when the verdict is formed, so "no checks" can never mean "all passed".
- The station **advises** the operator. It has no connection to the line's controls and never removes a unit itself.

## Options turned down
- **Pass on doubt to keep the line moving:** this hides exactly the failures that matter.
- **Automatic rejection:** at the line's ~2% defect rate, about 7 in 10 held units are good (see results). An actuator would throw away good product, and a person is needed to judge it.

## Consequences
- "No decision" counts against the system as a false alarm on good units, and never for it as a catch on defects.
- The operator still has work to do. The system narrows where they look; it does not replace them.
