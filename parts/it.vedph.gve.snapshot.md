---
layout: default
title: GVE Snapshot Part
parent: Parts
grand_parent: Reference
nav_order: 31
---

# GVE Snapshot Part

- 🔑 `it.vedph.gve.snapshot`
- ⚙️ [model](https://github.com/vedph/gve-core/blob/master/docs/gve-snapshot-part.md)
- 🎯 A base text with all the changes made to it on the document, so that each of its versions can be rebuilt and displayed.

![snapshot editor](img/snapshot01.png)

A 🚩 _snapshot_ is like a recipe: it has a **base text**, and a list of **operations** which transform it step by step. Each operation takes a version of the text and produces the next one: `v0` is the base text, `v1` the output of the first operation, and so on.

👉 This page is a quick guide. For full details, see the [snapshot editor guide](https://vedph.github.io/gve-doc/usage/ux-snapshot.html).

## Concepts

- **characters**: each character of the base text has a numeric ID, shown below it. Characters added later get new IDs, and IDs are never reused.
- **operations**: _replace_, _delete_, _add_ (before or after), _move_ (before or after), _swap_, and _annotate_. Annotate is the only one which does not change the text: use it for signs which are not part of the text, e.g. numbers written above words to reorder them.
- **features**: name=value pairs (📚 `snapshot-feat-names`, `snapshot-feat-values`) telling what an operation means, and how it looks on the document (e.g. its color). Two of them are special: `log` describes the operation in plain words, and `version` marks its output as a meaningful stage of the text, rather than just an intermediate step.
- **sources**: who or what made the change, each with a type (📚 `snapshot-source-types`) and an ID (📚 `snapshot-source-ids`).
- **rank**: how certain the operation is (0=not specified, 1=most probable, etc.).
- **group ID**: any short name connecting operations which belong together.

## Editor

At the top you can choose between two editors, which work on the same data: **simple**, where you type operations as text, and **advanced**, where you fill forms. Below them there is the **rendition**. Drag the bars between the panes to resize them, or maximize the editor to fill the whole window.

⚠️ Only **save** stores your work, together with the whole part. **Close** discards any unsaved changes.

### Simple Editor

For a new snapshot, first type or paste the base text and click **set base text**. Then write your operations in the other pane, one per line, each followed by its features:

```txt
$goethe:hand
replace ; at 4 with :
  - r_fore-color=orange
  - *log:="Replace semicolon with colon."
add "." after lines
  @punctuation
```

- an operation finds its text by searching it: `; at 4` is the semicolon in line 4, `2 and` is the second `and`.
- lines starting with `-` are the features of the operation above, and `@` is its group ID.
- lines starting with `$` are sources (`$ID:TYPE`), and apply to all the operations below them.
- lines starting with `#` are comments.

While you type, the text pane highlights what the current operation refers to. Press CTRL+SPACE for suggestions, and hover on a line to get an explanation of it. Errors are underlined in red, warnings in yellow: press F8 to move to the next one.

Click the run button (or press ALT+SHIFT+R) to execute the operations and update the rendition.

⚠️ Setting a new base text removes all the operations. To keep them, copy their text before, and paste it back after.

### Advanced Editor

The **text** tab has the base text, and the **operations** tab the list of operations. You can add, edit, duplicate, move and delete operations, or run them up to a specific one. You can also add features or sources to several operations at once, by typing their numbers (e.g. `2, 5-7`).

![advanced editor: operations](img/snapshot02.png)

When editing an operation, pick its **type** first, because the other fields depend on it:

- **at** is the ID of the first character, and **run** the number of characters. Rather than typing them, you can select the characters in the text view of the result. Move and swap also have a target (**to**).
- **value** is the new text for replacements and additions.
- **input tag** and **output tag** are usually left blank. Set the input tag only when the operation must start from an earlier version.
- features are listed at the bottom, and sources are in their own tab. Picking a feature name also sets its usual options.

![advanced editor: operation](img/snapshot03.png)

After running the operations, you can inspect each version below the list: click a character to see its features.

### Rendition

The rendition shows how the text changes from one version to the next, with the signs drawn on it. Use its toolbar to move through the versions, play them all, zoom, or download the picture. The other panels list the versions, compare the current text with the previous one, and show the details of the current operation.

![rendition](img/snapshot04.png)
