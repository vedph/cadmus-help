---
layout: default
title: Apparatus Fragment
parent: Fragments
grand_parent: Reference
nav_order: 1
---

# Apparatus Fragment

- 🔑 `fr.it.vedph.apparatus`
- ⚙️ [model](https://github.com/vedph/cadmus-core/blob/master/docs/models/philology/apparatus-layer-fragment.md)
- 🎯 A critical apparatus for the selected text, with its variants, witnesses, authors, and notes.

![apparatus](img/apparatus01.png)

The fragment has an optional **tag** (📚 `apparatus-tags`) and a list of entries, each being a variant or a note. The line below the list is a live preview of how the entries look like in an apparatus.

![apparatus: entry](img/apparatus02.png)

For each entry, first pick its **type**:

- _replacement_: a variant which replaces the text.
- _addition before_ or _addition after_: a variant which adds something before or after the text.
- _note_: just a note, without any variant.

Then specify:

- the **value**, i.e. the text of the variant. Leave it empty for an omission. The **normalized value** is its form in standard orthography, useful for searching.
- **accepted**, when the variant is the one accepted in the text.
- **subrange**, when the variant refers only to some of the words selected for the whole fragment.
- **tag** and **group ID**, to classify entries and to connect those belonging together, even in different fragments.
- **note**, for anything else.
- the **witnesses** (📚 `apparatus-witnesses`) having the variant, each with an optional note, e.g. _in rasura_.
- the **authors** (📚 `apparatus-authors`) who proposed or accepted it, each with an optional location (e.g. a page number), tag (📚 `apparatus-author-tags`), and note.
