# C4 Level 3: Component, Web App

This diagram zooms into the Web App. It shows the components that the code is split into, and
how a request moves through them. It is for developers.

```mermaid
flowchart TB
    user(["<b>End user</b><br/>[Person]"])
    subgraph webBoundary ["Web App [Container: Next.js 16]"]
        middleware["<b>Middleware</b><br/>[Component: next-auth/jwt]<br/>Sends signed-out users to login and signed-in users to the dashboard"]
        pages["<b>Pages</b><br/>[Component: Next.js App Router]<br/>Dashboard, document editor, trash and login pages"]
        layoutui["<b>Layout UI</b><br/>[Component: React]<br/>Sidebar, top bar and user menu"]
        editor["<b>Editor</b><br/>[Component: Tiptap in React]<br/>Rich-text editor, toolbar and extensions"]
        store["<b>Save State Store</b><br/>[Component: Zustand]<br/>Saving and last-saved state"]
        docapi["<b>Document API</b><br/>[Component: Route handlers]<br/>Lists, creates, reads, updates and soft-deletes documents"]
        perms["<b>Permission Helpers</b><br/>[Component: TypeScript]<br/>requireAuth and checkPermission"]
        authcfg["<b>Auth Config</b><br/>[Component: next-auth v4]<br/>Providers, Prisma adapter and JWT callbacks"]
        prismac["<b>Prisma Client</b><br/>[Component: Prisma 6]<br/>The one shared database client"]
    end
    google["<b>Google OAuth</b><br/>[External System]"]
    github["<b>GitHub OAuth</b><br/>[External System]"]
    db[("<b>Database</b><br/>[Container: PostgreSQL 15]")]

    user -->|"Requests pages using<br/>[HTTPS]"| middleware
    middleware -->|"Passes the request to"| pages
    pages -->|"Shows the editor using"| editor
    pages -->|"Shows the layout using"| layoutui
    editor -->|"Reports save state to"| store
    pages -->|"Calls /api/documents using<br/>[JSON over HTTPS]"| docapi
    docapi -->|"Checks the session and roles with"| perms
    docapi -->|"Reads and writes documents using"| prismac
    perms -->|"Reads the session through"| authcfg
    perms -->|"Reads permission rows using"| prismac
    authcfg -->|"Stores users and accounts using<br/>[PrismaAdapter]"| prismac
    authcfg -->|"Signs users in using<br/>[OAuth 2.0]"| google
    authcfg -->|"Signs users in using<br/>[OAuth 2.0]"| github
    prismac -->|"Reads and writes using<br/>[SQL over TCP]"| db

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class user c4person
    class db c4container
    class google,github c4external
    class middleware,pages,layoutui,editor,store,docapi,perms,authcfg,prismac c4component
    style webBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Middleware | Component | next-auth/jwt `getToken` | Redirects signed-out users from the app pages to `/login`, and signed-in users from `/login` to `/dashboard` | `src/middleware.ts` |
| Pages | Component | Next.js App Router, React | Dashboard, document editor, trash and login pages; the app layout | `src/app/(app)/`, `src/app/(auth)/`, `src/app/page.tsx` |
| Layout UI | Component | React, Tailwind CSS | Sidebar, top bar and user menu | `src/components/layout/` |
| Editor | Component | Tiptap 3 in React | Creates the editor, its toolbar and its extensions; reports HTML on each change | `src/components/editor/` |
| Save State Store | Component | Zustand 5 | Holds `isSaving` and `lastSavedAt` for the "Saving..." and "Saved" labels | `src/stores/editor-store.ts` |
| Document API | Component | Next.js route handlers | List, create, read, update and soft-delete documents | `src/app/api/documents/route.ts`, `src/app/api/documents/[id]/route.ts` |
| Permission Helpers | Component | TypeScript | `requireAuth` for the session and `checkPermission` for the role rules | `src/lib/auth-helpers.ts` |
| Auth Config | Component | next-auth v4 | Providers, the Prisma adapter, JWT callbacks, and the `/api/auth` handler | `src/lib/auth.ts`, `src/app/api/auth/[...nextauth]/route.ts` |
| Prisma Client | Component | Prisma 6 | One shared client, cached outside production | `src/lib/prisma.ts` |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Middleware | Pages | Lets a request through, or redirects it | Next.js middleware |
| Pages | Editor | Renders the editor on the document page | React |
| Editor | Save State Store | Sets saving and saved state | Zustand |
| Pages | Document API | Loads, saves and lists documents | JSON over HTTPS |
| Document API | Permission Helpers | Checks the session and the role | Function call |
| Document API | Prisma Client | Reads and writes documents | Function call |
| Permission Helpers | Auth Config | Reads the session | `getServerSession` |
| Permission Helpers | Prisma Client | Reads `document_permissions` and the owner | Function call |
| Auth Config | Prisma Client | Stores users, accounts and sessions through the adapter | `PrismaAdapter` |
| Auth Config | Google OAuth | Signs users in | OAuth 2.0 over HTTPS |
| Auth Config | GitHub OAuth | Signs users in | OAuth 2.0 over HTTPS |
| Prisma Client | Database | Reads and writes | SQL over TCP |

## Notes

* The Layout UI and Pages both run in the browser after the first load. The route handlers run
  on the server.
* `src/middleware.ts` does not use the Auth Config. It reads the token with `getToken`.
* There is no component diagram for the Database container: it is a data store, with no code of
  its own. Its tables are in [C4 Level 4](04-code.md).

**Evidence:** `src/middleware.ts`, `src/lib/auth.ts`, `src/lib/auth-helpers.ts`,
`src/lib/prisma.ts`, `src/app/api/documents/route.ts`, `src/app/api/documents/[id]/route.ts`,
`src/components/editor/Editor.tsx`, `src/stores/editor-store.ts`, `src/components/layout/Sidebar.tsx`
