---
layout: default
title: Historical Events Part
parent: Parts
grand_parent: Reference
nav_order: 33
---

# Historical Events Part

- 🔑 `it.vedph.historical-events`
- ⚙️ [model](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/historical-events-part.md)
- 🎯 Events of any type connected to the item, with their places, dates, and related entities. For instance, the biography of a person can be described as a list of events like birth, marriage, appointments, travels, death, etc.

![events: general data](img/historical-events01.png)

Each event in the list is edited in two tabs.

In **general**:

- the **type** (📚 `event-types`) is picked from a [tree](../bricks/thesaurus-picker.md). It also defines which relations are available in the other tab, so pick it first.
- the **EID** is a short human-friendly identifier for the event, which can be used to link it from elsewhere, e.g. `dante-birth`.
- **tag** (📚 `event-tags`), **description** and **note** are free.
- the **chronotopes** are the places and/or dates of the event, edited with the [asserted chronotope brick](../bricks/asserted-chronotope.md).
- the **assertion** tells how certain the event as a whole is: check it to edit the [assertion](../bricks/assertion.md).

In **related** you connect the event with the entities which took part in it: for instance, the mother in a birth. For each entity, pick the **relation** (📚 `event-relations`) and then its target, which is a [link](../bricks/pin-links.md) to an internal or external resource.

![events: related entities](img/historical-events02.png)

💡 The relations list includes only those fit for the event's type. If you change the type later, a warning icon marks those relations which no longer fit it.

⚠️ Accept the related entity being edited before accepting the event: a message reminds you when it has not been saved yet.
