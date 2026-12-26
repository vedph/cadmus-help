---
layout: default
title: Manuscript Contents Part
parent: Parts
grand_parent: Reference
nav_order: 6
---

# Manuscript Contents Part

- 🔑 `it.vedph.codicology.contents`
- ⚙️ [model](https://github.com/vedph/cadmus-codicology/blob/master/docs/cod-contents-part.md)
- 🎯 The works found in a manuscript, each with its location, author, title, _incipit_, _explicit_ and annotations.

![contents](img/contents01.png)

Add an entry for each work, in their order of appearance. The only thing you always need is where the work is in the manuscript (**ranges**, see [codicological location](../bricks/cod-location.md)).

- **EID**: a short identifier used to link this content from elsewhere.
- **authority ID**: a [link](../bricks/pin-links.md) to the work in an external or internal resource.
- **author** and **title** identify the work according to modern conventions, while **claimed author** and **claimed title** are those found in the manuscript, together with the ranges where they are found. Your project may hide the author.
- **location** is the portion of the work found here, e.g. `Inf. I - Par. XXXIII`. If your project defines citation schemes, click the button next to it to build it with the [citation brick](../bricks/citation.md).
- **incipit** and **explicit** are the first and last words of the text.
- the **states** (📚 `cod-content-states`) are a [set of flags](../bricks/flag-set.md) telling e.g. that the text is headless or incomplete.
- the **tag** (📚 `cod-content-tags`) can be used to group contents.

Two more panels collect:

- **gaps**: missing portions of the text, each with its start and end. Both have a type (📚 `cod-content-gap-types`) and a tag (📚 `cod-content-gap-tags`).
- **annotations**: any additional text connected to the content, like titles, rubrics, or glosses, each with its type (📚 `cod-content-annotation-types`), range, features (📚 `cod-content-annotation-features`), languages (📚 `cod-content-annotation-languages`), and text.
