---
layout: default
title: Manuscript Layouts Part
parent: Parts
grand_parent: Reference
nav_order: 10
---

# Manuscript Layouts Part

- 🔑 `it.vedph.codicology.layouts`
- ⚙️ [model](https://github.com/vedph/cadmus-codicology/blob/master/docs/cod-layouts-part.md)
- 🎯 The page layouts used in a manuscript, with dimensions, ruling and pricking.

![layouts](img/layouts01.png)

Add an entry for each different layout. For each of them:

- **sample** is the sheet which was measured, while **ranges** are all the sheets having this layout (see [codicological location](../bricks/cod-location.md)).
- describe the ruling with its techniques (📚 `cod-layout-ruling-techniques`) and Derolez type (📚 `cod-layout-derolez`), and the **pricking** (📚 `cod-layout-prickings`).
- **cols** is the number of columns. You can add any other [count](../bricks/decorated-counts.md), e.g. of lines (📚 `decorated-count-ids`).
- the **tag** (📚 `cod-layout-tags`) can be used to group layouts.

Dimensions are [measurements](../bricks/physical-measurements.md), but you do not have to enter them one by one: type the **layout formula**, look at its drawing to check it, and import the dimensions from it.

A formula lists all the measures (in mm) of the page, from top to bottom and then from left to right. For instance, in:

```txt
250 × 160 = 30 / 5 [170 / 5] 40 × 15 [5 / 50 / 5* (20) 5 / 40] 5 / 15
```

- `250 × 160` is the size of the sheet (height × width);
- after `=` you find the measures along the height, and after the next `×` those along the width;
- `[` and `]` enclose the written area;
- `/` separates the other measures;
- `(20)` is the space between two columns.
