---
layout: default
title: Asserted IDs
parent: Bricks
grand_parent: Reference
nav_order: 3
---

# Asserted IDs

- ⚙️ [model](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/asserted-id.md)
- 🎯 Identifiers from external resources, each with an optional level of certainty.

![asserted IDs](img/asserted-ids01.png)

Each identifier has:

- a **value**, i.e. the identifier itself.
- an optional **scope**, telling which resource it belongs to, e.g. `viaf`.
- an optional **label**, i.e. a human-friendly name for what is identified.
- an optional **tag** to classify it.
- an optional [assertion](assertion.md) about its certainty.

When available, use the [lookup](lookup.md) to find the identifier by name, rather than typing it.

👉 For links which can also target objects inside the database, see [pin links](pin-links.md).
