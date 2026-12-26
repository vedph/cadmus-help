---
layout: default
title: Epigraphic Formula Patterns Part
parent: Parts
grand_parent: Reference
nav_order: 20
---

# Epigraphic Formula Patterns Part

- 🔑 `it.vedph.epigraphy.formula-patterns`
- ⚙️ [model](https://github.com/vedph/cadmus-epigraphy/blob/master/docs/epi-formula-patterns-part.md)
- 🎯 The patterns of an epigraphic formula, i.e. its fixed and variable components.

![formula patterns](img/formula-patterns01.png)

A formula has one or more **patterns**, i.e. variants. Each pattern has an optional **EID**, language (📚 `epi-formula-pattern-languages`), and tag (📚 `epi-formula-pattern-tags`), and a sequence of 🚩 _tokens_, which are of two types:

- _literals_, i.e. fixed text, consisting of one or more words.
- _placeholders_, representing something which changes in each inscription. Its value is just a name of your choice.

For instance, `dis manibus X` has the literals `dis` and `manibus`, and a placeholder `X` for the name of the deceased.

For each token, type its **values**, one per line: more values mean alternative forms. Check **placeholder** or **optional** when required, and add as many **tags** as you need to describe it, e.g. its case (📚 `epi-formula-token-tags`, from a [tree](../bricks/thesaurus-picker.md)).
