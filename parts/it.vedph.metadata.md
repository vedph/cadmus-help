---
layout: default
title: Metadata Part
parent: Parts
grand_parent: Reference
nav_order: 41
---

# Metadata Part

- 🔑 `it.vedph.metadata`
- ⚙️ [model](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/metadata-part.md)
- 🎯 Any generic metadata for the item, as a list of name and value pairs.

![metadata](img/metadata01.png)

Each metadatum has a **name** (📚 `metadata-names`) and a **value**, and optionally a **type** telling the nature of the value (📚 `metadata-types`). Your project may hide the type.

👉 The name `eid` (=entity ID) is special: by convention, it assigns a human-friendly identifier to the item. You need it when you want the item to be the target of a [link](../bricks/pin-links.md). An item can have more than one `eid`.
