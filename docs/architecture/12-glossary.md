# 12. Glossary

| Term | Meaning in this repository |
|------|----------------------------|
| ADR | Architecture Decision Record. A short file that records one decision. See [the ADR folder](../adr/README.md). |
| arc42 | The architecture documentation template used in this folder. |
| Autosave | Saving the document body 2 seconds after the last change (`src/app/(app)/documents/[id]/page.tsx`). |
| `checkPermission` | Helper that decides whether a user has at least a given role on a document (`src/lib/auth-helpers.ts`). |
| Commenter | Permission role that sits above viewer and below editor. The role exists in the schema. No feature uses it yet. |
| Editor (role) | Permission role that can change a document. Needed for PATCH. |
| Hocuspocus | A WebSocket server for Yjs. Named in the root README and `plan.md`. Not in the code. |
| JWT | JSON Web Token. The session format used by next-auth in this app. |
| Middleware | Next.js code that runs before a page is served. Here it redirects unsigned users (`src/middleware.ts`). |
| Next.js App Router | The routing system in the `src/app` folder. Folders become URLs. |
| OAuth | The sign-in protocol used by Google and GitHub. |
| Owner | The user whose id is in `documents.ownerId`. The owner always has full access. |
| PATCH | HTTP method used to update some fields of a document. |
| Prisma | The ORM that maps TypeScript to the PostgreSQL tables (`prisma/schema.prisma`). |
| Route group | A folder in parentheses, such as `(app)`. It groups pages without adding a URL segment. |
| RBAC | Role-based access control. Here the roles are VIEWER, COMMENTER, EDITOR and ADMIN, plus the owner. |
| RTM | Requirements traceability matrix. See [the matrix](../requirements/traceability-matrix.md). |
| Soft delete | Marking a row as deleted with `deletedAt` instead of removing it. |
| Tiptap | The rich-text editor library, built on ProseMirror. |
| Trash | The list of soft-deleted documents, shown on `/trash`. |
| Viewer | Permission role that can read a document. The default role for a new permission row. |
| Yjs | A CRDT library for real-time collaboration. Named in the root README and `plan.md`. Not in the code. |
| Zustand | Small state library used for the save status (`src/stores/editor-store.ts`). |
