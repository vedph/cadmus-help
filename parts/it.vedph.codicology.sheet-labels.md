---
layout: default
title: Manuscript Sheet Labels Part
parent: Parts
grand_parent: Reference
nav_order: 13
---

# Manuscript Sheet Labels Part

- 🔑 `it.vedph.codicology.sheet-labels`
- ⚙️ [model](https://github.com/vedph/cadmus-codicology/blob/master/docs/cod-sheet-labels-part.md)
- 🎯 The quires of a manuscript, and all the labels found on its sheets: numberings, catchwords, signatures.

![sheet labels](img/sheet-labels01.png)

The **labels** tab is a table with one row for each page of the manuscript in its current arrangement (1r, 1v, 2r, 2v...), and one column for each labelling system. A column's name starts with its type, optionally followed by a dot and a name of your choice (e.g. `n.modern`):

- `q`: quires. There is only one such column.
- `n`: numbering.
- `c`: catchwords.
- `s`: quire signatures.
- `r`: quire register signatures.

The typical procedure is:

1. use the **adder** to add rows, by picking their type (e.g. body, or endleaves) and count.
2. use the **adder** to add columns, starting from quires.
3. use the **action** to fill a column all at once: pick the column, type a formula, and run it.
4. adjust by hand the cells which do not follow the pattern. Each cell has buttons to edit its value, note, and features. The available features depend on the column's type (e.g. 📚 `cod-labels-col-q-features` for quires, or `cod-labels-col-n-features` for numberings).

The edit button next to the column picker lets you describe the column as a whole, e.g. for numberings their system (📚 `cod-numbering-systems`), technique (📚 `cod-numbering-techniques`), position (📚 `cod-numbering-positions`), and colors (📚 `cod-numbering-colors`). For quires, you can describe their general features (📚 `cod-quire-features`) and add notes.

### Formulas

A formula tells where to start, how many labels to add, and the first label. Numbers and letters are then automatically incremented:

| formula      | effect                                                             |
| ------------ | ------------------------------------------------------------------ |
| `1x2=q1/4`   | 2 quires of 4 sheets each, starting from quire 1 at sheet 1        |
| `1r%16=1`    | 16 pages numbered from 1                                           |
| `1r*3=xi`    | 3 sheets numbered xi, xii, xiii on 1r, 2r, 3r                      |
| `1r 3r 5r:=1`| just the listed pages, numbered 1, 2, 3 (ranges are allowed, too)  |

So, `*` counts sheets, and `%` counts pages. Put the value between double quotes when it must be repeated as it is. Rows which do not exist yet are added only for quires, unless you check **auto-append**.

Quires are displayed as `N.S/T`, where N=quire number, S=sheet number in the quire, T=total sheets in the quire.

💡 The **help** tab in the editor has the full reference about formulas.

### Endleaves

![endleaves](img/sheet-labels02.png)

In the **endleaves** tab you can describe the endleaves you added to the table, each with its material (📚 `cod-endleaf-materials`), [place and/or date](../bricks/asserted-chronotope.md), and note.
