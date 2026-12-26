---
layout: default
title: Parts
parent: Reference
nav_order: 2
has_children: true
has_toc: false
---

# Parts

Parts are the sections of data which build an item. Each has its own editor.

## Common Controls

Most of the editors work in the same way:

- **lists**: click the button with `+` to add an entry. The buttons next to each entry let you edit it, move it up or down, or delete it.
- **entries**: the entry being edited opens below the list. When finished, click the check button to accept your changes, or the cross button to discard them.
- **saving**: accepting an entry just updates the list. 👉 Click **save** to store the whole part, or **close** to leave the editor.
- **required fields** are marked with `*`. You cannot save until they are all filled.
- **thesauri** (📚): when your project defines a closed list of values for a field, you pick its value from the list; otherwise you can type any text. So, the same field may look different from one project to another.

## Editors

- [asserted historical dates](it.vedph.asserted-historical-dates.md): one or more dates, each with an optional level of certainty.
- [bibliography](it.vedph.bibliography.md): a self-contained bibliography, with full data for each entry. Use it when your project has no external bibliography to refer to; otherwise see [documental references](it.vedph.doc-references.md) or [external bibliography](it.vedph.ext-bibliography.md).
- [categories](it.vedph.categories.md): one or more categories assigned to the item, picked from a closed list or tree.
- [chronotopes](it.vedph.chronotopes.md): one or more places and/or dates connected to the item, each with an optional level of certainty.
- [manuscript bindings](it.vedph.codicology.bindings.md): the binding(s) of a manuscript, with materials, size, place and date.
- [manuscript contents](it.vedph.codicology.contents.md): the works found in a manuscript, each with its location, author, title, _incipit_, _explicit_ and annotations.
- [manuscript decorations](it.vedph.codicology.decorations.md): the decorations of a manuscript, each analyzed into any number of elements.
- [manuscript edits](it.vedph.codicology.edits.md): interventions on the text of a manuscript, like corrections, erasures, annotations, ownership notes, etc.
- [manuscript hands](it.vedph.codicology.hands.md): the hands who wrote a manuscript, with their description and the places where each of them appears.
- [manuscript layouts](it.vedph.codicology.layouts.md): the page layouts used in a manuscript, with dimensions, ruling and pricking.
- [manuscript location ranges](it.vedph.codicology.location-ranges.md): one or more ranges of sheets in a manuscript, with an optional note.
- [manuscript material description](it.vedph.codicology.material-dsc.md): the material description of a manuscript via its codicological units, and its palimpsest sheets.
- [manuscript sheet labels](it.vedph.codicology.sheet-labels.md): the quires of a manuscript, and all the labels found on its sheets: numberings, catchwords, signatures.
- [manuscript shelfmarks](it.vedph.codicology.shelfmarks.md): the current shelfmark of a manuscript, and optionally the past ones.
- [manuscript watermarks](it.vedph.codicology.watermarks.md): the watermarks found in the sheets of a manuscript.
- [comment](it.vedph.comment.md): a comment on the item, combining free text with references, links, categories and keywords.
- [decorated counts](it.vedph.decorated-counts.md): counts of anything relevant to the item (e.g. lines, columns, sheets), each with an optional tag and note.
- [district location](it.vedph.district-location.md): the location of the item, expressed by a hierarchy of administrative or geographic divisions (e.g. country, region, city, site).
- [documental references](it.vedph.doc-references.md): a set of short documental references.
- [epigraphic formula patterns](it.vedph.epigraphy.formula-patterns.md): the patterns of an epigraphic formula, i.e. its fixed and variable components.
- [epigraphic scripts](it.vedph.epigraphy.scripts.md): the scripts used in an inscription.
- [epigraphic signs](it.vedph.epigraphy.signs.md): the paleographic description of the letters and other signs in an inscription.
- [epigraphic support fragments](it.vedph.epigraphy.support-frr.md): the fragments of a broken epigraphic support, with their position in the whole.
- [epigraphic support](it.vedph.epigraphy.support.md): the object bearing an inscription, with its material, type, size, and the areas of its text.
- [epigraphic technique](it.vedph.epigraphy.technique.md): the techniques and tools used to write an inscription.
- [external bibliography](it.vedph.ext-bibliography.md): references to works stored in the Cadmus bibliographic database, shared by all the items.
- [external IDs](it.vedph.external-ids.md): identifiers assigned to the item by external resources (e.g. catalogs, authority files, ontologies).
- [flags](it.vedph.flags.md): a set of yes/no features for the item, picked from a closed list.
- [asserted locations](it.vedph.geo.asserted-locations.md): one or more geographic locations defined by their coordinates, each with an optional level of certainty.
- [asserted toponyms](it.vedph.geo.asserted-toponyms.md): one or more names for a place, each with an optional level of certainty.
- [GVE snapshot](it.vedph.gve.snapshot.md): a base text with all the changes made to it on the document, so that each of its versions can be rebuilt and displayed.
- [historical date](it.vedph.historical-date.md): a single date for the item, with optional documental references.
- [historical events](it.vedph.historical-events.md): events of any type connected to the item, with their places, dates, and related entities. For instance, the biography of a person can be described as a list of events like birth, marriage, appointments, travels, death, etc.
- [iconographic instructions](it.vedph.iconography.instructions.md): the instructions left for the artist in a manuscript, telling what to paint and how.
- [index keywords](it.vedph.index-keywords.md): keywords for the item, distributed into one or more indexes.
- [keywords](it.vedph.keywords.md): a list of plain keywords for the item, each with its language.
- [lemma](it.vedph.lexicography.lemma.md): the lemma of a lexical entry, with its forms.
- [word collocations](it.vedph.lexicography.word-collocations.md): the typical combinations of a word with others, each illustrated by examples.
- [word forms](it.vedph.lexicography.word-forms.md): the forms of a word, e.g. the inflected forms of a lemma.
- [word senses](it.vedph.lexicography.word-senses.md): the senses of a word, with their definitions and examples.
- [metadata](it.vedph.metadata.md): any generic metadata for the item, as a list of name and value pairs.
- [names](it.vedph.names.md): one or more proper names (of persons, places, etc.) for the item.
- [note](it.vedph.note.md): a free [Markdown](https://www.markdownguide.org) text note.
- [physical measurements](it.vedph.physical-measurements.md): any number of named measurements for the item, like height, width, depth, diameter, etc.
- [physical states](it.vedph.physical-states.md): the state of preservation of the item, possibly at different times.
- [pin links](it.vedph.pin-links.md): links to internal, external or taxonomic resources.
- [taxonomy nodes](it.vedph.taxo-store-nodes.md): one or more entries picked from a taxonomy shared by all the items, which you may also extend while editing.
- [tiled text](it.vedph.tiled-text.md): a text laid out in rows of tiles, where each tile is a portion of text with any number of additional data. This is the base text for layers when your annotations refer to tiles.
- [token text](it.vedph.token-text.md): a text divided into lines. This is the base text for layers when your annotations refer to words.
