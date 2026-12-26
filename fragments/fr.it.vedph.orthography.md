---
layout: default
title: Orthography Fragment
parent: Fragments
grand_parent: Reference
nav_order: 5
---

# Orthography Fragment

- 🔑 `fr.it.vedph.orthography`
- ⚙️ [model](https://github.com/vedph/cadmus-core/blob/master/docs/models/philology/orthography-layer-fragment.md)
- 🎯 The difference between the selected text and its standard (or attested) orthography, optionally described as a set of editing operations.

![orthography](img/orthography01.png)

When the text has a non-standard form, e.g. `bixit` for `vixit`, type the standard form in **reference**. If instead your text is in standard orthography, type there the attested form. You can add its **language** (📚 `orthography-languages`) and **tags** (📚 `orthography-tags`). This is often enough. If you also want to classify what changes, describe it with **operations**, which transform one form into the other.

- by default, operations start from the text and get to the reference form. Check **ref. → text** for the opposite direction.
- click the automatic button to let the editor find the operations by comparing the two forms. Then you can adjust them, and add tags and notes.
- while there are operations, the reference form is locked, because they depend on it. Remove them to change it.

Each operation can be edited either by filling the form, or by typing it as text and parsing it. In the form, **at** is the position of the first character involved (from 1), **run** is their count, **text** is their value, and **to** is the target position for movements and swaps. You can also pick characters from the text to set the positions.

| operation     | text example       | meaning                                       |
| ------------- | ------------------ | --------------------------------------------- |
| replace       | `"b"@1="v"`        | replace `b` at 1 with `v`                     |
| delete        | `"b"@1!`           | delete `b` at 1                               |
| insert before | `@1+="h"`          | insert `h` before 1                           |
| insert after  | `@2=+"s"`          | insert `s` after 2                            |
| move before   | `"x"@3>@1`         | move `x` from 3 to before 1                   |
| move after    | `"x"@1->@3`        | move `x` from 1 to after 3                    |
| swap          | `"a"@1<>"b"@3`     | swap `a` at 1 and `b` at 3                    |

You can append to each operation its tags (📚 `orthography-op-tags`) between square brackets, and a note between braces: e.g. `"b"@1="v" [vowel] {a note}`.
