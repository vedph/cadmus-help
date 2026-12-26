---
layout: default
title: Word Collocations Part
parent: Parts
grand_parent: Reference
nav_order: 38
---

# Word Collocations Part

- 🔑 `it.vedph.lexicography.word-collocations`
- ⚙️ [model](https://github.com/vedph/cadmus-lexicography/blob/master/docs/word-collocations-part.md)
- 🎯 The typical combinations of a word with others, each illustrated by examples.

![word collocations](img/word-collocations01.png)

A 🚩 _collocation_ is a pattern of 🚩 _tokens_, each representing a word by its part of speech (📚 `lex-word-ctoken-pos-tags`), with optional features (📚 `lex-word-ctoken-features`). One of them is the **head**, i.e. the word you are describing, and others can be **optional**. A **rank** can be used to sort collocations by importance, and a **tag** (📚 `lex-word-collocation-tags`) to group them.

For instance, `la prefettura applica, decide, emette` is an example for the pattern NOUN + VERB, where the noun is the head.

Each example is a sequence of literals, i.e. words, connected to the pattern by the number of their token; use 0 for connective words which are not in the pattern, like the article `la`. A token can have more literals when they are alternative, like the three verbs above, and each can have a tag (📚 `lex-word-cliteral-tags`) and a note.

### Batch Entry

The quickest way to enter collocations is typing them as text, one per line:

```txt
(1) <NOUN>+VERB: la <Prefettura> [applica, decide, emette (provvedimenti)]
```

- `(1)` is the optional rank.
- the pattern comes next, with its tokens separated by `+`, and ends with a colon. The head is between `<` and `>`.
- the example follows: the head is again between `<` and `>`, and alternatives are between `[` and `]`, separated by commas. Notes are between `(` and `)`.
