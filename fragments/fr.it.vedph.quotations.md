---
layout: default
title: Quotations Fragment
parent: Fragments
grand_parent: Reference
nav_order: 7
---

# Quotations Fragment

- 🔑 `fr.it.vedph.quotations`
- ⚙️ [model](https://github.com/vedph/cadmus-core/blob/master/docs/models/philology/quotations-layer-fragment.md)
- 🎯 The source(s) of the selected text, when it is a literary quotation.

![quotations](img/quotations01.png)

Each entry is a source for the quotation. Usually there is just one.

- pick the **author** first, and then the **work**: the list includes only the works of that author (📚 `quotation-works`).
- **citation** is the location in the work, e.g. `1.23`.
- **citation URI** is the optional address of that passage in some online resource.
- **variant** is the original text, when the quotation differs from it.
- the **tag** (📚 `quotation-tags`) can be used to classify the quotation, e.g. to tell literal quotations from paraphrases.
- the **note** is free.
