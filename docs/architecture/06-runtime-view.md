# 6. Runtime view

Four scenarios from the code. Each diagram follows the code path, so the names match the source.

## Scenario 1: sign in with Google or GitHub

```mermaid
sequenceDiagram
    participant U as User browser
    participant MW as Middleware
    participant L as Login page
    participant A as next-auth route
    participant P as OAuth provider
    participant DB as PostgreSQL

    U->>MW: GET /dashboard
    MW-->>U: redirect to /login with callbackUrl
    U->>L: GET /login
    U->>A: sign in with provider
    A->>P: redirect for consent
    P-->>A: callback with code
    A->>DB: create or find user and account (PrismaAdapter)
    A-->>U: session cookie (JWT), redirect to /dashboard
```

Source: `src/middleware.ts`, `src/app/(auth)/login/page.tsx`, `src/app/api/auth/[...nextauth]/route.ts`, `src/lib/auth.ts`. The JWT callback stores `user.id` in the token, and the session callback copies it to `session.user.id`.

## Scenario 2: create and open a document

```mermaid
sequenceDiagram
    participant U as User browser
    participant D as Dashboard page
    participant API as /api/documents
    participant H as requireAuth
    participant DB as PostgreSQL

    U->>D: start a new document
    D->>API: POST /api/documents with empty body
    API->>H: requireAuth
    H-->>API: user id from session
    API->>DB: create document with title "Untitled Document"
    DB-->>API: new document
    API-->>D: 201 with document
    D-->>U: navigate to /documents/id
    U->>API: GET /api/documents/id
    API->>DB: checkPermission then find document
    API-->>U: 200 with document
```

Source: `src/app/(app)/dashboard/page.tsx`, `src/app/api/documents/route.ts`, `src/app/api/documents/[id]/route.ts`, `src/lib/auth-helpers.ts`.

## Scenario 3: edit and autosave

```mermaid
sequenceDiagram
    participant U as User
    participant E as Editor (Tiptap)
    participant Page as Document page
    participant API as PATCH /api/documents/id
    participant DB as PostgreSQL

    U->>E: type text
    E->>Page: onUpdate with HTML
    Page->>Page: reset 2 second timer
    Note over Page: no change for 2 seconds
    Page->>API: PATCH with contentHtml
    API->>DB: checkPermission EDITOR then update
    DB-->>API: updated document
    API-->>Page: 200
    Page-->>U: "Saved just now" label
```

If the PATCH fails, the page does not show an error. The label stays as it was (see [risk R-04](11-risks-and-technical-debt.md)).

## Scenario 4: move to trash and restore (current behaviour)

```mermaid
sequenceDiagram
    participant U as Owner
    participant T as Trash page
    participant API as /api/documents/id
    participant DB as PostgreSQL

    U->>API: DELETE /api/documents/id (owner only)
    API->>DB: set deletedAt to now
    API-->>U: "Document moved to trash"
    U->>T: open /trash
    T->>API: GET /api/documents?deleted=true
    API-->>T: list of trashed documents
    U->>T: click Restore
    T->>API: PATCH with deletedAt null
    API-->>T: 400 "No valid fields to update"
    Note over T,API: restore fails because deletedAt is not an allowed field
```

Source: `src/app/api/documents/[id]/route.ts` (the allowed fields are `title`, `content`, `contentHtml`, `wordCount`), `src/app/(app)/trash/page.tsx`. The trash page's permanent delete sends `?permanent=true`, which the DELETE handler ignores. See [risk R-01](11-risks-and-technical-debt.md).
