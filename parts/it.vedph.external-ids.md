---
layout: default
title: External IDs Part
parent: Parts
grand_parent: Reference
nav_order: 27
---

# External IDs Part

- 🔑 `it.vedph.external-ids`
- ⚙️ [model](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/external-ids-part.md)
- 🎯 Identifiers assigned to the item by external resources (e.g. catalogs, authority files, ontologies).

![external IDs](img/external-ids01.png)

This part is just a wrapper for the [asserted IDs brick](../bricks/asserted-ids.md): each ID has a value, and optionally a **scope** telling which resource it comes from (📚 `external-id-scopes`), a **tag** (📚 `external-id-tags`), and an [assertion](../bricks/assertion.md).

👉 When you also need to link other objects inside the Cadmus database, or taxonomies, use [pin links](it.vedph.pin-links.md).
