---
layout: default
title: External Bibliography Part
parent: Parts
grand_parent: Reference
nav_order: 26
---

# External Bibliography Part

- 🔑 `it.vedph.ext-bibliography`
- ⚙️ [model](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/ext-bibliography-part.md)
- 🎯 References to works stored in the Cadmus bibliographic database, shared by all the items.

![external bibliography](img/ext-bibliography01.png)

The part contains just a list of works, each with an optional **tag** (📚 `ext-biblio-work-tags`) and **note** specific to this item. The data of each work are stored once in the bibliographic database, so that you do not have to repeat them.

- the **works list** at the top shows the works you picked. You can view, edit, remove or reorder them. Removing a work from the list does not delete it from the database.
- the **works browser** at the bottom is where you find the works to pick. Set any filters (type, language, author, title, years, key, keyword, container) and apply them; by default a work must match all of them, unless you check **match any**. For keywords, type the language, a colon, and the keyword, e.g. `eng:stemma`. Then click the check button next to a work to pick it.

When the work you want is missing, click **new** to add it. Check **container** first to browse or add containers (e.g. journals or miscellaneous books) rather than works.

⚠️ Editing or deleting a work in the browser affects the shared database, and thus all the items referring to it.
