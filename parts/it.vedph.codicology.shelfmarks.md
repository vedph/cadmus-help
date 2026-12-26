---
layout: default
title: Manuscript Shelfmarks Part
parent: Parts
grand_parent: Reference
nav_order: 14
---

# Manuscript Shelfmarks Part

- 🔑 `it.vedph.codicology.shelfmarks`
- ⚙️ [model](https://github.com/vedph/cadmus-codicology/blob/master/docs/cod-shelfmarks-part.md)
- 🎯 The current shelfmark of a manuscript, and optionally the past ones.

![shelfmarks](img/shelfmarks01.png)

Each shelfmark has a **city** (📚 `cod-shelfmark-cities`), a **library** (📚 `cod-shelfmark-libraries`), an optional **fund**, and a **location**, which is the shelfmark itself. In some projects the city is filled automatically when you pick the library.

👉 The current shelfmark should have no **tag**. When adding past shelfmarks, assign a tag (📚 `cod-shelfmark-tags`) to all of them.
