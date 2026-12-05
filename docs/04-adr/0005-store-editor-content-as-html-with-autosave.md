---
status: accepted
date: 2026-03-19
decision-makers: project maintainers
---

# Store editor content as HTML with autosave

## Context and Problem Statement

The editor is Tiptap (see [ADR-0007](0007-use-tiptap-for-rich-text-editing.md)). The root
`README.md` and `plan.md` plan real-time editing with Yjs and a Hocuspocus server, but the code
has neither. Instead, the editor calls `editor.getHTML()` on each change, and the document page
sends `contentHtml` to `PATCH /api/documents/[id]` 2 seconds after the last change. How should the
document body be stored and saved?

## Decision Drivers

* Simple to build and to read.
* Few requests to the server while the user types.
* The body can be rendered on the server.

## Considered Options

* HTML string in `documents.contentHtml`, saved with a debounced PATCH (chosen)
* Yjs CRDT with a Hocuspocus server
* Tiptap JSON in the `documents.content` column

## Decision Outcome

Chosen option: "HTML string in `documents.contentHtml`, saved with a debounced PATCH", because it
is the simplest way to keep the body that works with the current single-user editor. The title is
saved on blur.

### Consequences

* Good, because the HTML can be rendered on the server and is easy to read.
* Good, because one request is sent per save, and the 2 second delay limits the request count.
* Bad, because two users who edit the same document overwrite each other. The last save wins.
* Bad, because save failures are not shown to the user. The save function has an empty `catch`.
* Bad, because the HTML has no size limit. `contentHtml` is a `Text` column.

### Confirmation

`src/components/editor/Editor.tsx` calls `editor.getHTML()` in `onUpdate`, and
`src/app/(app)/documents/[id]/page.tsx` debounces the save with `setTimeout(..., 2000)`. The
`documents` model in `prisma/schema.prisma` has `contentHtml`. Moving to real-time editing needs a
new ADR that supersedes this one.

## Pros and Cons of the Options

### Yjs CRDT with a Hocuspocus server

* Good, because several users can edit at once and offline changes can be merged (inferred).
* Bad, because it needs a second server process, binary document state and more code on both
  sides (inferred).
* Neutral, because it is planned in `README.md` and `plan.md` but not built. The reason it is not
  in the code is not in the repository.

### Tiptap JSON in the `content` column

* Good, because the document is structured and easier to process than HTML (inferred).
* Bad, because the conversion and the server-side rendering need more code (inferred).
* Neutral, because the app does not use this option. The `content` column is written as an empty
  string on create and is never updated by the UI.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`src/components/editor/Editor.tsx`, `src/app/(app)/documents/[id]/page.tsx`,
`src/app/api/documents/[id]/route.ts`, `prisma/schema.prisma`. The original reasoning was not
recorded; points marked (inferred) are reconstructed.

Real-time editing later needs a data migration from HTML to the new format. The `content` column
is unused and may be removed or reused by a future decision. See
[arc42 §11](../02-arc42/11-risks-and-technical-debt.md), risks R-04 and R-08.
