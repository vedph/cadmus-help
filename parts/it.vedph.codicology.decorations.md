---
layout: default
title: Manuscript Decorations Part
parent: Parts
grand_parent: Reference
nav_order: 7
---

# Manuscript Decorations Part

- 🔑 `it.vedph.codicology.decorations`
- ⚙️ [model](https://github.com/vedph/cadmus-codicology/blob/master/docs/cod-decorations-part.md)
- 🎯 The decorations of a manuscript, each analyzed into any number of elements.

![decorations](img/decorations01.png)

This part has two levels:

- a 🚩 _decoration_ is a whole, e.g. an opening page or a set of initials. It has a name and an **ID**, some features (📚 `cod-decoration-flags`), [places and dates](../bricks/asserted-chronotope.md), [references](../bricks/doc-references.md), and a note. It can also have **artists**, each with type (📚 `cod-decoration-artist-types`), name, [IDs](../bricks/pin-links.md), styles, and the elements they worked on; your project may hide them.
- an 🚩 _element_ is a component of the decoration, e.g. a frame, a figure, or an initial.

Elements can be arranged in a tree: assign a **key** to an element (e.g. `e1`), and pick it as the **parent key** of the elements it contains.

![decoration element: general](img/decorations02.png)

First pick the element's **type** (📚 `cod-decoration-element-types`), because it defines which fields you see. The data are distributed into three tabs:

- **general**: how many instances there are, where they are ([ranges](../bricks/cod-location.md)), [links](../bricks/pin-links.md) (e.g. to an iconographic taxonomy), and features (📚 `cod-decoration-element-flags`).
- **typologies**: typologies (📚 `cod-decoration-element-typologies`), subject, colors (📚 `cod-decoration-element-colors`), precious metals (📚 `cod-decoration-element-gildings`), techniques (📚 `cod-decoration-element-techniques`), tools (📚 `cod-decoration-element-tools`), positions (📚 `cod-decoration-element-positions`), and relation with the text. Most of these are [sets of flags](../bricks/flag-set.md) which depend on the element's type.
- **description**: a free description, images, references and a note.

![decoration element: typologies](img/decorations03.png)

⚠️ Accept the element first, and then the decoration containing it, before saving.
