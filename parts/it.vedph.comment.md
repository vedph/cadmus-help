---
layout: default
title: Comment Part
parent: Parts
grand_parent: Reference
nav_order: 16
---

# Comment Part

- 🔑 `it.vedph.comment`
- ⚙️ [model](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/comment-part.md)
- 🎯 A comment on the item, combining free text with references, links, categories and keywords.

![comment: text](img/comment01.png)

Only the text is typically required; all the rest is there when you want to make your comment easier to find and to connect to other data.

- **comment**: the text, in [Markdown](https://www.markdownguide.org), with its preview, and an optional **tag** (📚 `comment-tags`). Some [typing shortcuts](../bricks/text-shortcuts.md) may be available.
- **references**: [documental references](../bricks/doc-references.md) supporting the comment, and [links](../bricks/pin-links.md) to other objects in the database or to external resources.
- **categories**: one or more categories picked from a [tree](../bricks/thesaurus-picker.md). This tab is present only when your project defines them (📚 `comment-categories`).
- **keywords**: any number of keywords, each with language (📚 `comment-keyword-languages`) and value, and optionally the index it belongs to (📚 `comment-keyword-indexes`), a tag (📚 `comment-keyword-tags`) and a note.

![comment: references and links](img/comment02.png)

![comment: categories](img/comment03.png)

![comment: keywords](img/comment04.png)

👉 To comment on a specific portion of a text rather than on the item as a whole, use the [comment fragment](../fragments/fr.it.vedph.comment.md), which has the same editor.
