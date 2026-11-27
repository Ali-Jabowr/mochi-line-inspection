# 01 · Judge appearance with anomaly detection trained on good units only

**Status:** accepted, September 2026

## Context
The line produces very few defects, and nobody has a labelled collection of them. The faults that matter are dents, squashed shapes, off-colour patches and foreign matter on the surface. Their variety is open-ended.

## Decision
Appearance is judged by **PatchCore**, an anomaly-detection method. It stores patch features of good units from a pretrained network and scores a new unit by how far its patches are from any stored one. It is trained on good units only.

## Options turned down
- **A supervised detector.** It needs hundreds of labelled examples of every defect type, and those do not exist. It also misses any type it was never shown. The best-known option also carries a copyleft licence that does not fit a closed product.
- **Hand-written colour rules only.** Cheap and explainable, but on the factory data they turned out to measure the light rather than the defect (see 07).

## Consequences
- It can start from good units alone, which are plentiful.
- It reports *how unusual* a unit is, not *what* is wrong. The operator sees a heatmap, not a defect name.
- The limit between normal and unusual must be set on held-out good units, and that limit is the most sensitive number in the system.
