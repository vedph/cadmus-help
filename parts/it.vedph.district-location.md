---
layout: default
title: District Location Part
parent: Parts
grand_parent: Reference
nav_order: 18
---

# District Location Part

- 🔑 `it.vedph.district-location`
- ⚙️ [model](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/district-location-part.md)
- 🎯 The location of the item, expressed by a hierarchy of administrative or geographic divisions (e.g. country, region, city, site).

![district location](img/district-location01.png)

The place is built like a [proper name](../bricks/proper-name.md), where each piece is a division: pick its type (📚 `district-name-piece-types`) and then type its value, or pick it when your project provides a closed list. Usually you proceed from the largest to the smallest division, and just stop at the level you know. The **language** (📚 `district-name-lang-entries`) is that of the names you are using.

Use the **note** for anything which does not fit this schema.

👉 To specify a location by its coordinates, see [asserted locations](it.vedph.geo.asserted-locations.md).
