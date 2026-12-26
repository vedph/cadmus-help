---
layout: default
title: Token Text Part
parent: Parts
grand_parent: Reference
nav_order: 49
---

# Token Text Part

- 🔑 `it.vedph.token-text`
- ⚙️ [model](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/token-text-part.md)
- 🎯 A text divided into lines. This is the base text for layers when your annotations refer to words.

![token text](img/token-text01.png)

Type or paste the text, with each line of the text on its own line. The **citation** is an optional conventional string connecting this text with others in the same larger unit, e.g. the number of a poem or chapter.

Two transformations help you prepare a pasted text:

- **normalize ws** removes extra spaces.
- **split at stops** breaks a prose text into lines after each full stop, question mark or exclamation mark.

👉 Words are what is separated by spaces: annotations refer to them by the number of their line and their position in it. For instance, `5.1` is the first word of line 5.

⚠️ Once the text has been annotated in layers, changing it might break the connection between annotations and text. Try to have a stable text before starting to annotate it.
