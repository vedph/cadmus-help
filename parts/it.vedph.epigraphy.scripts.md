---
layout: default
title: Epigraphic Scripts Part
parent: Parts
grand_parent: Reference
nav_order: 21
---

# Epigraphic Scripts Part

- 🔑 `it.vedph.epigraphy.scripts`
- ⚙️ [model](https://github.com/vedph/cadmus-epigraphy/blob/master/docs/epi-scripts-part.md)
- 🎯 The scripts used in an inscription.

![scripts](img/scripts01.png)

Add an entry for each script in the inscription. Usually there is just one.

- **system** (📚 `epi-script-systems`) is the writing system. This is not present when your project does not need it.
- **script** (📚 `epi-scripts`) is the type of script, e.g. gothic.
- **casing** (📚 `epi-script-casings`) is the prevalent letter case.
- **features** (📚 `epi-script-features`) are a [set of flags](../bricks/flag-set.md) for anything else worth noticing, e.g. abbreviations, ligatures, or punctuation.
