---
layout: default
title: Names Part
parent: Parts
grand_parent: Reference
nav_order: 42
---

# Names Part

- 🔑 `it.vedph.names`
- ⚙️ [model](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/names-part.md)
- 🎯 One or more proper names (of persons, places, etc.) for the item.

![names](img/names01.png)

This is a list of [proper names](../bricks/proper-name.md): each has a **language** (📚 `name-languages`), an optional **tag** (📚 `name-tags`), and any number of pieces of different types (📚 `name-piece-types`), like first name, last name, epithet, etc.

Add more names when the same entity is known under several names, e.g. in different languages, or as a pseudonym. You can add an [assertion](../bricks/assertion.md) to each name when it is uncertain.
