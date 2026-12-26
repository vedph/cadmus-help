---
layout: default
title: Codicological Location
parent: Bricks
grand_parent: Reference
nav_order: 7
---

# Codicological Location

- ⚙️ [model](https://github.com/vedph/cadmus-codicology/blob/master/docs/cod-location.md)
- 🎯 The location of something in a manuscript, from a sheet down to a single word, typed as a short text.

![codicological location](img/cod-location01.png)

The simplest location is just a sheet number followed by `r` (=recto) or `v` (=verso), like `12r`. A range has two locations separated by a dash. When several ranges are allowed, separate them with a space.

| example         | meaning                                                      |
| --------------- | ------------------------------------------------------------ |
| `12`            | sheet 12, as a whole                                         |
| `12r`           | sheet 12 recto                                               |
| `12r-15v`       | from sheet 12 recto to sheet 15 verso                        |
| `1r-4v 8r`      | from 1 recto to 4 verso, and 8 recto                         |
| `12ra`          | sheet 12 recto, first column (`b`=second column, etc.)       |
| `12r.5`         | sheet 12 recto, line 5                                       |
| `12ra.5@amor`   | the word `amor` in line 5 of the first column of 12 recto    |
| `12"bis"r`      | sheet 12 _bis_, recto                                        |
| `^12r`          | as `12r`, but the number is displayed as Roman (XII)         |
| `x:12r`         | sheet 12 recto in the numbering system named `x`             |
| `(1r)`, `(/1r)` | first front endleaf, first back endleaf                      |
| `[]`, `[/]`     | front cover, back cover                                      |

👉 Unless you specify another system, numbers refer to the physical sequence of sheets, whatever is written on them. If you only know the label found on the sheet, type it between quotes without a number: e.g. `"III"`.

The word after `@` should occur only once in its line; otherwise, the location would be ambiguous.
