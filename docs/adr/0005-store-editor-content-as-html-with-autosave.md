# ADR-0005: Store editor content as HTML with autosave

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the earliest dated evidence is not in the repository.

## Context
The editor is Tiptap. The root `README.md` and `plan.md` plan real-time editing with Yjs and a Hocuspocus server. The code does not have those. Instead, the editor calls `editor.getHTML()` on each change, and the document page sends `contentHtml` to `PATCH /api/documents/[id]` 2 seconds after the last change (`src/components/editor/Editor.tsx`, `src/app/(app)/documents/[id]/page.tsx`). The `documents` table has `contentHtml` and an unused `content` column.

## Decision
We store the document body as an HTML string in `documents.contentHtml`, and save it with a debounced PATCH request. The title is saved on blur.

## Alternatives Considered
### Alternative 1: Yjs CRDT with a Hocuspocus server
- **Pros**: Real-time multi-user editing. Offline merges.
- **Cons**: A second server process, binary document state, and more code in the client and server.
- **Why not**: This was planned in `README.md` and `plan.md`, but it is not in the code. The reason for dropping it is not in the repository (inferred: the features it enables are not built yet).

### Alternative 2: Tiptap JSON stored in the `content` column
- **Pros**: A structured document, which is easier to process than HTML.
- **Cons**: More code to convert and to render on the server.
- **Why not**: The repository does not say (inferred). The app stores HTML only. The `content` column is written as an empty string on create.

## Consequences
### Positive
- Simple to build and to read. The HTML can be rendered on the server.
- One request per save, with a 2 second delay that limits the request count.

### Negative
- Two users editing the same document overwrite each other. The last save wins.
- Save failures are not shown to the user.
- HTML is stored without a size limit.

### Risks
- Moving to real-time editing later needs a data migration from HTML to a new format. The `content` column is unused and may be removed or reused by a future decision.
