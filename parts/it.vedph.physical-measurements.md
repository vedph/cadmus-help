---
layout: default
title: Physical Measurements Part
parent: Parts
grand_parent: Reference
nav_order: 44
---

# Physical Measurements Part

- 🔑 `it.vedph.physical-measurements`
- ⚙️ [model](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/physical-measurements-part.md)
- 🎯 Any number of named measurements for the item, like height, width, depth, diameter, etc.

![physical measurements](img/physical-measurements01.png)

Measurements are edited with the [physical measurements brick](../bricks/physical-measurements.md): each has a name (📚 `physical-size-set-names`), a value with its unit (📚 `physical-size-units`), and an optional tag (📚 `physical-size-dim-tags`).

When your project defines some formulas, a table shows the values calculated from your measurements, e.g. an area from height and width. These values are only displayed, not stored.
