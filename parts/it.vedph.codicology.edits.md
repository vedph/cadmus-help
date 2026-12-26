---
layout: default
title: Manuscript Edits Part
parent: Parts
grand_parent: Reference
nav_order: 8
---

# Manuscript Edits Part

- 🔑 `it.vedph.codicology.edits`
- ⚙️ [model](https://github.com/vedph/cadmus-codicology/blob/master/docs/cod-edits-part.md)
- 🎯 Interventions on the text of a manuscript, like corrections, erasures, annotations, ownership notes, etc.

![edits](img/edits01.png)

Each entry is an intervention, with its **type** (📚 `cod-edit-types`) and location ([ranges](../bricks/cod-location.md)). All the other data are optional:

- **EID**, to link the edit from elsewhere, and **tag** (📚 `cod-edit-tags`), to group edits.
- **techniques** (📚 `cod-edit-techniques`), **colors** (📚 `cod-edit-colors`), and **position** in the page (📚 `cod-edit-positions`).
- **language** (📚 `cod-edit-languages`) and **text**, when the intervention adds some text.
- [date](../bricks/historical-date.md), and author, as one or more [links](../bricks/pin-links.md).
- a free **description** and [references](../bricks/doc-references.md).
