---
layout: default
title: Word Forms Part
parent: Parts
grand_parent: Reference
nav_order: 39
---

# Word Forms Part

- 🔑 `it.vedph.lexicography.word-forms`
- ⚙️ [model](https://github.com/vedph/cadmus-lexicography/blob/master/docs/word-forms-part.md)
- 🎯 The forms of a word, e.g. the inflected forms of a lemma.

![word forms](img/word-forms01.png)

Each form has:

- a **type** (📚 `lex-word-form-types`), e.g. written or spoken.
- a part of speech (📚 `lex-pos-tags`).
- a **value**, and optionally a **prefix** (📚 `lex-word-form-prefixes`) and **suffix** (📚 `lex-word-form-suffixes`). For instance, in `to take off` the value is `take`, the prefix `to`, and the suffix `off`.
- grammatical **features** (📚 `lex-word-form-features`), e.g. singular or feminine.
- **tags** about its usage (📚 `lex-word-form-tags`), e.g. archaic or informal.
- a **note**.

Part of speech, features and tags are picked from a [tree](../bricks/thesaurus-picker.md).
