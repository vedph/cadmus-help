---
layout: default
title: Epigraphic Support Part
parent: Parts
grand_parent: Reference
nav_order: 24
---

# Epigraphic Support Part

- 🔑 `it.vedph.epigraphy.support`
- ⚙️ [model](https://github.com/vedph/cadmus-epigraphy/blob/master/docs/epi-support-part.md)
- 🎯 The object bearing an inscription, with its material, type, size, and the areas of its text.

![support: general](img/support01.png)

In the **general** tab, only the **material** (📚 `epi-support-materials`) is required. You can add the type of the object (📚 `epi-support-object-types`), e.g. slab or column, its [size](../bricks/physical-size.md), and a note.

The **layout** tab lists the text areas, i.e. the portions of the surface with text. Each has a type (📚 `epi-support-text-area-types`), a layout (📚 `epi-support-text-area-layouts`), features (📚 `epi-support-text-area-features`), an optional [size](../bricks/physical-size.md), and an optional frame, with its type (📚 `epi-support-text-area-frame-types`) and description.

![support: layout](img/support02.png)

The **features** tab has any [counts](../bricks/decorated-counts.md) you need, e.g. of rows or columns, and a [set of flags](../bricks/flag-set.md) for the whole support (📚 `epi-support-features`), e.g. whether it is _in situ_.

![support: features](img/support03.png)

👉 When the support is broken, describe its fragments with [support fragments](it.vedph.epigraphy.support-frr.md).
