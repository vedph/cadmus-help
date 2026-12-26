---
layout: default
title: Proper Name
parent: Bricks
grand_parent: Reference
nav_order: 23
---

# Proper Name

- ⚙️ [model](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/proper-name.md)
- 🎯 A name of any type (person, place, etc.), built with one or more typed pieces.

![proper name](img/proper-name01.png)

A name has a **language**, an optional **tag**, and one or more **pieces**. For instance, `Dante Alighieri` has a first name (`Dante`) and a last name (`Alighieri`). Splitting names into pieces allows sorting and searching them properly.

To add a piece, click the add button, pick its **type**, and type its **value**, or pick it when there is a list of values. You can edit, remove or move each piece.

👉 The types are defined by your project. Some of them can be used only once in a name (marked by `*`), and some projects also define the order of the pieces.

You can add an [assertion](assertion.md) when the name is uncertain.
