---
layout: default
title: Asserted Toponyms Part
parent: Parts
grand_parent: Reference
nav_order: 30
---

# Asserted Toponyms Part

- 🔑 `it.vedph.geo.asserted-toponyms`
- ⚙️ [model](https://github.com/vedph/cadmus-geo/blob/master/docs/asserted-toponyms-part.md)
- 🎯 One or more names for a place, each with an optional level of certainty.

![asserted toponyms](img/asserted-toponyms01.png)

Each toponym has a [proper name](../bricks/proper-name.md), with its language (📚 `geo-name-languages`), pieces (📚 `geo-name-piece-types`), tag (📚 `geo-name-tags`), and [assertion](../bricks/assertion.md). The toponym as a whole can also have an **EID**, to link it from elsewhere, and a **tag** (📚 `geo-toponym-tags`), e.g. to tell ancient names from modern ones.
