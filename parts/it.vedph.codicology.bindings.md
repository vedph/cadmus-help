---
layout: default
title: Manuscript Bindings Part
parent: Parts
grand_parent: Reference
nav_order: 5
---

# Manuscript Bindings Part

- 🔑 `it.vedph.codicology.bindings`
- ⚙️ [model](https://github.com/vedph/cadmus-codicology/blob/master/docs/cod-bindings-part.md)
- 🎯 The binding(s) of a manuscript, with materials, size, place and date.

![bindings](img/bindings01.png)

Add an entry for each binding: usually this is the current one, plus any past binding you know of. Use the **tag** (📚 `cod-binding-tags`) to tell them apart.

For each binding, specify the material of its **cover** (📚 `cod-binding-cover-materials`) and **board** (📚 `cod-binding-board-materials`), a free **description**, and optionally its [size](../bricks/physical-size.md) and its [place and/or date](../bricks/asserted-chronotope.md).
