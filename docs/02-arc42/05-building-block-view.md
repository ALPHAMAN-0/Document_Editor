# 5. Building block view

This section shows the parts of the code and what each one is responsible for. The diagrams with
the same parts, drawn with C4 notation, are in the [C4 model](../03-c4-model/README.md).

## Level 1: whole system

Whitebox of the Web App. See [C4 Level 2](../03-c4-model/02-container.md) for the containers and
[C4 Level 3](../03-c4-model/03-component.md) for the components.

```mermaid
flowchart TD
    Browser["Browser"]
    Middleware["Middleware (src/middleware.ts)"]
    Pages["Pages (src/app)"]
    API["REST route handlers (src/app/api)"]
    Editor["Editor (src/components/editor)"]
    Layout["Layout UI (src/components/layout)"]
    Store["Save State Store (src/stores)"]
    Auth["Auth Config (src/lib/auth.ts)"]
    Helpers["Permission Helpers (src/lib/auth-helpers.ts)"]
    PrismaClient["Prisma Client (src/lib/prisma.ts)"]
    DB[("Database (prisma/schema.prisma)")]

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

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Pages | Dashboard, document editor, trash and login pages | `src/app/(app)/`, `src/app/(auth)/` |
| Root layout and home | Global HTML shell, and the redirect from `/` to `/dashboard` | `src/app/layout.tsx`, `src/app/page.tsx` |
| Middleware | Redirects signed-out users from app pages to `/login`, and signed-in users from `/login` to `/dashboard` | `src/middleware.ts` |
| REST route handlers | Document list, create, read, update and soft delete; sign-in endpoints | `src/app/api/` |
| Editor | Tiptap editor, toolbar and extension list | `src/components/editor/` |
| Layout UI | Sidebar, top bar and user menu | `src/components/layout/` |
| UI primitives | Button, dialog, dropdown menu, input, avatar, toast, skeleton | `src/components/ui/` |
| Save State Store | Zustand store with `isSaving` and `lastSavedAt` | `src/stores/editor-store.ts` |
| Auth Config | next-auth options: providers, adapter, JWT callbacks | `src/lib/auth.ts` |
| Permission Helpers | `requireAuth`, `checkPermission` and the role order | `src/lib/auth-helpers.ts` |
| Prisma Client | One shared client instance | `src/lib/prisma.ts` |
| Data model | Models and enums | `prisma/schema.prisma` |
| Utilities | Date formatting and class-name merging | `src/lib/utils.ts` |
| Session type | Adds `user.id` to the session type | `src/types/next-auth.d.ts` |

## Level 2: REST route handlers

Whitebox of the route handlers. See [C4 Level 3](../03-c4-model/03-component.md) for the same
parts.

| Route | Methods in code | Auth and role checks |
|-------|-----------------|----------------------|
| `/api/auth/[...nextauth]` | GET, POST (re-exported from `src/lib/auth.ts`) | next-auth flow |
| `/api/documents` | GET (list, with `q`, `sort`, `page`, `limit`, `deleted`), POST (create) | `requireAuth`. The list shows owned and permitted documents. |
| `/api/documents/[id]` | GET (read), PATCH (update `title`, `content`, `contentHtml`, `wordCount`), DELETE (soft delete) | `requireAuth`. GET needs VIEWER, PATCH needs EDITOR, DELETE needs the owner. |

## Level 2: editor

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Editor wrapper | Creates the Tiptap editor, and sends the HTML on each change | `src/components/editor/Editor.tsx` |
| Toolbar | Formatting controls | `src/components/editor/EditorToolbar.tsx` |
| Extension list | StarterKit, underline, text align, placeholder, links, images, tables, highlight, text colour, task lists, code blocks with highlighting, typography | `src/components/editor/extensions/index.ts` |
| Document page | Loads the document, debounced save of the body, save on title blur | `src/app/(app)/documents/[id]/page.tsx` |

## Not in the code

The root `README.md` lists `collab-server/`, `components/comments/`, `components/documents/`,
`lib/s3`, `lib/redis` and `tests/`. None of these folders or files exist in the repository.

**Evidence:** `src/app/`, `src/components/`, `src/lib/`, `src/stores/`, `src/middleware.ts`, `prisma/schema.prisma`
