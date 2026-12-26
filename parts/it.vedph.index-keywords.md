---
layout: default
title: Index Keywords Part
parent: Parts
grand_parent: Reference
nav_order: 35
---

# Index Keywords Part

- 🔑 `it.vedph.index-keywords`
- ⚙️ [model](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/index-keywords-part.md)
- 🎯 Keywords for the item, distributed into one or more indexes.

![index keywords](img/index-keywords01.png)

Each keyword has a **language** (📚 `languages`) and a **value**, plus:

- the **index** it belongs to (📚 `keyword-indexes`), e.g. an index of persons and one of places. Your project may hide this field when there is a single index.
- a **tag** (📚 `keyword-tags`) to further group keywords.
- a **note**.

👉 If you just need plain keywords, use the simpler [keywords part](it.vedph.keywords.md).
