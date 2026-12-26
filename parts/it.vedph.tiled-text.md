---
layout: default
title: Tiled Text Part
parent: Parts
grand_parent: Reference
nav_order: 48
---

# Tiled Text Part

- 🔑 `it.vedph.tiled-text`
- ⚙️ [model](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/tiled-text-part.md)
- 🎯 A text laid out in rows of tiles, where each tile is a portion of text with any number of additional data. This is the base text for layers when your annotations refer to tiles.

![tiled text](img/tiled-text01.png)

Each tile usually corresponds to a word, but it can be any portion of text. The **citation** is an optional conventional string connecting this text with others in the same larger unit, e.g. the number of a poem or chapter.

- use the buttons to add rows, and tiles in each row. You can drag tiles to reorder them.
- select a tile and press F2 to edit its text, or F3 to edit its data.
- in the **Data** tab you edit the data of the selected row or tile, as a list of keys and values. Use the filter to find a key when there are many of them.

⚠️ Once the text has been annotated in layers, changing it might break the connection between annotations and text. Try to have a stable text before starting to annotate it.
