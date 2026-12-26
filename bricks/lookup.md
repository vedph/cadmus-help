---
layout: default
title: Lookup
parent: Bricks
grand_parent: Reference
nav_order: 14
---

# Lookup

- ⚙️ [component](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-lookup/README.md)
- 🎯 Finding an entity in an external resource by typing a part of its name, rather than entering its identifier by hand.

![lookup](img/lookup01.png)

If there are several resources, first pick the **provider**. Then type some letters of the name, and pick the entity you want from the list of results. According to the provider and to your project, you may find some additional controls:

- a **scope** to restrict the search.
- an **options** button to change how the search works.
- a **more** button to search with more details.
- an **open link** button to see the picked entity in its website.

These are the resources which can be available. Your project defines which ones you can use:

| provider    | entities                                             |
| ----------- | ---------------------------------------------------- |
| Biblissima+ | manuscripts, persons, works, places, iconography     |
| DBpedia     | anything having an entry in Wikipedia                |
| GeoNames    | places                                               |
| Iconclass   | iconographic subjects                                |
| MOL         | authority entries from Manus Online                  |
| MUFI        | special characters used in medieval texts            |
| Pleiades    | ancient places                                       |
| VIAF        | persons, works, organizations from library catalogs  |
| WHG         | historical places (World Historical Gazetteer)       |
| Zotero      | bibliographic records from a Zotero library          |

⚠️ Results come from external websites, so you need an internet connection, and a provider may sometimes be slow or unavailable.
