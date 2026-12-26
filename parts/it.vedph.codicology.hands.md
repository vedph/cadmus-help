---
layout: default
title: Manuscript Hands Part
parent: Parts
grand_parent: Reference
nav_order: 9
---

# Manuscript Hands Part

- 🔑 `it.vedph.codicology.hands`
- ⚙️ [model](https://github.com/vedph/cadmus-codicology/blob/master/docs/cod-hands-part.md)
- 🎯 The hands who wrote a manuscript, with their description and the places where each of them appears.

![hands](img/hands01.png)

The **hands** tab lists all the hands; adding or editing one opens the **hand** tab. Each hand has a **name** (e.g. `A`, or `main hand`), an **EID** to link it from elsewhere, and optionally some **identifications**, which are [links](../bricks/pin-links.md) to the scribe. Its other data are in these panels:

- **descriptions**: how the hand looks. Each description has a **key** (e.g. `d1`), a text, optional [notes](../bricks/note-set.md) about initials, corrections, punctuation and abbreviations, and its characteristic **signs**.
- **instances**: where the hand appears ([ranges](../bricks/cod-location.md)) and what it wrote there, with its script(s) (📚 `cod-hand-scripts`), typologies (📚 `cod-hand-typologies`), colors (📚 `cod-hand-colors`), [place and/or date](../bricks/asserted-chronotope.md), and images (📚 `cod-image-types`). Use **dsc. key** to pick the description which fits this instance, and **rank** when the attribution to this hand is uncertain (1=most probable).
- **subscriptions**: the text of the hand's subscriptions, each with its location and language (📚 `cod-hand-subscription-languages`).
- **references**: [documental references](../bricks/doc-references.md) about the hand.

![hand: instances](img/hands02.png)

A **sign** is a letter, abbreviation, or any other mark typical of the hand, with its type (📚 `cod-hand-sign-types`), a sample location, and a description. If the sign has a special character, you can [look it up](../bricks/lookup.md) in MUFI.

![hand: descriptions](img/hands03.png)

⚠️ Accept the item being edited in each panel first, and then the hand, before saving.
