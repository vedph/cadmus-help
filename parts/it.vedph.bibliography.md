---
layout: default
title: Bibliography Part
parent: Parts
grand_parent: Reference
nav_order: 2
---

# Bibliography Part

- 🔑 `it.vedph.bibliography`
- ⚙️ [model](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/bibliography-part.md)
- 🎯 A self-contained bibliography, with full data for each entry. Use it when your project has no external bibliography to refer to; otherwise see [documental references](it.vedph.doc-references.md) or [external bibliography](it.vedph.ext-bibliography.md).

![bibliography: general data](img/bibliography01.png)

Each entry in the list is a work, edited in three tabs:

- **General**: the work's **type** (📚 `bibliography-types`), **tag** (📚 `bibliography-tags`), **language** (📚 `bibliography-languages`), **title** and **note**, and its **authors**, each with last name, first name and an optional role (📚 `bibliography-author-roles`). The **key** is any short conventional identifier you use to cite the work, like `Rossi 1963`.
- **Container**: data about what contains the work (e.g. the journal for an article, or the book for a chapter), with its own authors or editors, number and pages, plus the publishing data: publisher, place, year, edition. For online resources, use **location** for the address and **access date** for the date of your last visit.
- **Keywords**: any number of keywords, each with its language.

![bibliography: container](img/bibliography02.png)
