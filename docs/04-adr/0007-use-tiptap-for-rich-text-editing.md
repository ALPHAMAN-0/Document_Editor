---
status: accepted
date: 2026-03-19
decision-makers: project maintainers
---

# Use Tiptap for rich-text editing

## Context and Problem Statement

The document editor needs headings, lists, tables, task lists, code blocks with syntax
highlighting, links, highlight, text colour and text alignment. It runs as a React client
component in a Next.js app. Which editor library should provide these features?

## Decision Drivers

* The rich-text features listed above, without building an editor from scratch.
* Works with React client components.
* Extensions can be added or removed in one place.

## Considered Options

* Tiptap 3 with `@tiptap/react` and its extensions (chosen)
* ProseMirror used directly, without Tiptap (inferred)
* Another editor library such as Lexical or Quill (inferred)

## Decision Outcome

Chosen option: "Tiptap 3 with `@tiptap/react` and its extensions", because it gives the required
features as ready-made extensions on top of ProseMirror, and its React hook fits the client
component in `src/components/editor/Editor.tsx`.

### Consequences

* Good, because the extension list is in one file, `src/components/editor/extensions/index.ts`.
* Good, because `editor.getHTML()` gives the HTML that is saved, as described in
  [ADR-0005](0005-store-editor-content-as-html-with-autosave.md).
* Bad, because the formatting toolbar in `src/components/editor/EditorToolbar.tsx` offers image
  insertion only by a URL typed into a browser prompt. No upload exists, although the root
  `README.md` describes S3 storage.
* Bad, because the root `README.md` names Tiptap v2, but the code uses Tiptap 3. See
  [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), risk R-11.

### Confirmation

`package.json` lists `@tiptap/react`, `@tiptap/starter-kit` and the extension packages at version
^3.20.4. `Editor.tsx` creates the editor with `useEditor` and `getExtensions()`.

## Pros and Cons of the Options

### ProseMirror used directly

* Good, because it gives full control of the document schema and the node views (inferred).
* Bad, because the toolbar commands, the extensions and the React binding would all be written
  by hand (inferred).

### Another editor library such as Lexical or Quill

* Good, because each has its own strengths in features and size (inferred).
* Bad, because switching would change the stored format and the extension code (inferred).

## More Information

Backfilled on 2026-12-06 from the code. Evidence: `package.json` (first added 2026-03-19),
`src/components/editor/Editor.tsx`, `src/components/editor/extensions/index.ts`,
`src/components/editor/EditorToolbar.tsx`. The original reasoning was not recorded; points marked
(inferred) are reconstructed.
