# 5. Building block view

## Level 1: whole system

```mermaid
flowchart TD
    Browser["Browser"]
    Middleware["Middleware (src/middleware.ts)"]
    Pages["Pages (src/app)"]
    API["REST route handlers (src/app/api)"]
    Editor["Editor UI (src/components/editor)"]
    Layout["Layout UI (src/components/layout)"]
    Store["Save state store (src/stores)"]
    Auth["Auth config (src/lib/auth.ts)"]
    Helpers["Auth helpers (src/lib/auth-helpers.ts)"]
    PrismaClient["Prisma client (src/lib/prisma.ts)"]
    DB[("PostgreSQL (prisma/schema.prisma)")]

    Browser --> Middleware
    Middleware --> Pages
    Browser --> Pages
    Pages --> Editor
    Pages --> Layout
    Editor --> Store
    Pages -->|"fetch"| API
    API --> Helpers
    API --> PrismaClient
    Helpers --> Auth
    Helpers --> PrismaClient
    Auth --> PrismaClient
    PrismaClient --> DB
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Pages | Dashboard, document editor, trash, login | `src/app/(app)/`, `src/app/(auth)/` |
| Root layout and home | Global HTML shell and redirect from `/` to `/dashboard` | `src/app/layout.tsx`, `src/app/page.tsx` |
| Middleware | Redirects unsigned users from app pages to `/login` | `src/middleware.ts` |
| REST route handlers | Document list, create, read, update, soft delete. Sign-in endpoints. | `src/app/api/` |
| Editor UI | Tiptap editor, toolbar, extension list | `src/components/editor/` |
| Layout UI | Sidebar, top bar, user menu | `src/components/layout/` |
| UI primitives | Button, dialog, dropdown, input, avatar, toast, skeleton | `src/components/ui/` |
| Save state store | Zustand store with `isSaving` and `lastSavedAt` | `src/stores/editor-store.ts` |
| Auth config | next-auth options: providers, adapter, JWT callbacks | `src/lib/auth.ts` |
| Auth helpers | `requireAuth`, `checkPermission` and role order | `src/lib/auth-helpers.ts` |
| Prisma client | Single shared client instance | `src/lib/prisma.ts` |
| Data model | Models and enums | `prisma/schema.prisma` |
| Utilities | Date formatting and class merging helpers | `src/lib/utils.ts` |
| Session type | Adds `user.id` to the session type | `src/types/next-auth.d.ts` |

## Level 2: REST route handlers

```mermaid
flowchart TD
    Auth["Sign-in handler (src/app/api/auth/[...nextauth]/route.ts)"]
    Docs["Documents collection (src/app/api/documents/route.ts)"]
    Doc["Single document (src/app/api/documents/[id]/route.ts)"]
    Helpers["Auth helpers (src/lib/auth-helpers.ts)"]
    Prisma["Prisma client (src/lib/prisma.ts)"]

    Docs --> Helpers
    Doc --> Helpers
    Docs --> Prisma
    Doc --> Prisma
    Auth --> Prisma
```

| Route | Methods in code | Auth and role checks |
|-------|-----------------|----------------------|
| `/api/auth/[...nextauth]` | GET, POST (re-exported from `src/lib/auth.ts`) | next-auth flow |
| `/api/documents` | GET (list, with `q`, `sort`, `page`, `limit`, `deleted`), POST (create) | `requireAuth`. List shows owned and permitted documents. |
| `/api/documents/[id]` | GET (read), PATCH (update title, content, contentHtml, wordCount), DELETE (soft delete) | `requireAuth`. GET needs VIEWER, PATCH needs EDITOR, DELETE needs owner. |

## Level 2: editor

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Editor wrapper | Creates the Tiptap editor, sends HTML on each change | `src/components/editor/Editor.tsx` |
| Toolbar | Formatting controls | `src/components/editor/EditorToolbar.tsx` |
| Extension list | Tiptap extensions: StarterKit, tables, task lists, highlight, colour, code blocks, links, typography | `src/components/editor/extensions/index.ts` |
| Document page | Loads a document, debounced save of body, save on title blur | `src/app/(app)/documents/[id]/page.tsx` |

## Not in the code

Not applicable: the root `README.md` lists `collab-server/`, `components/comments/`, `components/documents/`, `lib/s3`, `lib/redis` and `tests/`. None of these folders or files exist in the repository.
