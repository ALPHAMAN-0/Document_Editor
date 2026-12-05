# 12. Glossary

This section lists the terms that the code and these docs use, in alphabetical order.

| Term | Meaning in this repository |
|------|----------------------------|
| ADR | Architecture Decision Record. A short file that records one decision. See [the ADR folder](../04-adr/README.md). |
| arc42 | The architecture documentation template used in this folder. |
| Autosave | Saving the document body 2 seconds after the last change (`src/app/(app)/documents/[id]/page.tsx`). |
| Commenter | Permission role between viewer and editor. The role exists in the schema, but no feature uses it yet. |
| `checkPermission` | Helper that decides whether a user has at least a given role on a document (`src/lib/auth-helpers.ts`). |
| C4 model | The diagram method used in the [C4 folder](../03-c4-model/README.md): context, container, component, code, deployment. |
| Document owner | The user whose id is in `documents.ownerId`. The owner always has full access. |
| Editor (role) | Permission role that can change a document. PATCH needs this role. |
| Hocuspocus | A WebSocket server for Yjs. Named in the root `README.md` and `plan.md`. Not in the code. |
| JWT | JSON Web Token. The session format that next-auth uses in this app. |
| MADR | Markdown Architectural Decision Records, the ADR format used here. |
| Middleware | Next.js code that runs before a page is served. Here it redirects signed-out users (`src/middleware.ts`). |
| Next.js App Router | The routing system in the `src/app` folder. Folders become URLs. |
| OAuth | The sign-in protocol that Google and GitHub use. |
| PATCH | HTTP method used to update some fields of a document. |
| Prisma | The ORM that maps TypeScript to the PostgreSQL tables (`prisma/schema.prisma`). |
| RBAC | Role-based access control. Here the roles are VIEWER, COMMENTER, EDITOR and ADMIN, plus the owner. |
| Route group | A folder in parentheses, such as `(app)`. It groups pages without adding a URL segment. |
| RTM | Requirements traceability matrix. See [the matrix](../05-rtm/README.md). |
| Soft delete | Marking a row as deleted with `deletedAt` instead of removing it. |
| Tiptap | The rich-text editor library, built on ProseMirror (`src/components/editor/`). |
| Trash | The list of soft-deleted documents, shown on `/trash`. |
| Viewer | Permission role that can read a document. The default role for a new permission row. |
| Yjs | A CRDT library for real-time collaboration. Named in the root `README.md` and `plan.md`. Not in the code. |
| Zustand | Small state library used for the save status (`src/stores/editor-store.ts`). |

**Evidence:** `src/lib/auth-helpers.ts`, `src/middleware.ts`, `src/stores/editor-store.ts`,
`prisma/schema.prisma`, `src/components/editor/`
