---
layout: default
title: Manuscript Material Description Part
parent: Parts
grand_parent: Reference
nav_order: 12
---

# Manuscript Material Description Part

- 🔑 `it.vedph.codicology.material-dsc`
- ⚙️ [model](https://github.com/vedph/cadmus-codicology/blob/master/docs/cod-material-dsc-part.md)
- 🎯 The material description of a manuscript via its codicological units, and its palimpsest sheets.

![material description](img/material-dsc01.png)

A 🚩 _codicological unit_ is a set of sheets or quires produced in a single operation, in the same place, time, and technique. If the manuscript is homogeneous, there is just one.

Each unit has its **ranges** (see [codicological location](../bricks/cod-location.md)), **material** (📚 `cod-unit-materials`), **format** (📚 `cod-unit-formats`), **state** (📚 `cod-unit-states`), [places and dates](../bricks/asserted-chronotope.md), and note. Use the **EID** to link the unit from elsewhere, and the **tag** (📚 `cod-unit-tags`) to group units. Check **no Gregory** when the unit does not follow Gregory's rule (hair side facing hair side, and flesh side facing flesh side).

For **palimpsests**, just specify the ranges, and optionally the [place and/or date](../bricks/asserted-chronotope.md) and a note.

👉 Endleaves are described with [sheet labels](it.vedph.codicology.sheet-labels.md).
