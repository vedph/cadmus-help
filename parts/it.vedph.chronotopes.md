---
layout: default
title: Chronotopes Part
parent: Parts
grand_parent: Reference
nav_order: 4
---

# Chronotopes Part

- 🔑 `it.vedph.chronotopes`
- ⚙️ [model](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/chronotopes-part.md)
- 🎯 One or more places and/or dates connected to the item, each with an optional level of certainty.

![chronotopes](img/chronotopes01.png)

A 🚩 _chronotope_ is a pair of place and date, where either can be missing. This part is a list of [asserted chronotopes](../bricks/asserted-chronotope.md): for instance, the place and date of production of a manuscript, followed by those of its later movements.

Use the **tag** of place and date (📚 `chronotope-place-tags`) to tell what they refer to, and their [assertions](../bricks/assertion.md) (📚 `chronotope-assertion-tags`) to tell how certain they are. You can add more chronotopes for the same event when there are alternative hypotheses, giving each its own rank.
