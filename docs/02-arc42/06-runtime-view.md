# 6. Runtime view

This section follows four scenarios from the code. Each diagram follows the code path, so its
participant names match the source and the [C4 model](../03-c4-model/README.md).

## Scenario 1: sign in with Google or GitHub

The user opens an app page, is sent to the login page, and signs in with a provider.

```mermaid
sequenceDiagram
    participant U as End user browser
    participant MW as Middleware
    participant L as Login page
    participant A as Auth Config
    participant P as OAuth provider
    participant DB as Database

    U->>MW: GET /dashboard
    MW-->>U: redirect to /login with callbackUrl
    U->>L: GET /login
    U->>A: sign in with provider
    A->>P: redirect for consent
    P-->>A: callback with code
    A->>DB: create or find user and account (PrismaAdapter)
    A-->>U: session cookie (JWT), redirect to /dashboard
```

The JWT callback stores `user.id` in the token, and the session callback copies it to
`session.user.id`. Source: `src/middleware.ts`, `src/app/(auth)/login/page.tsx`,
`src/app/api/auth/[...nextauth]/route.ts`, `src/lib/auth.ts`.

## Scenario 2: create and open a document

The dashboard creates a document with an empty body. The new document opens in the editor, and the
editor loads it.

```mermaid
sequenceDiagram
    participant U as End user browser
    participant D as Dashboard page
    participant API as Document API
    participant H as requireAuth
    participant DB as Database

    U->>D: start a new document
    D->>API: POST /api/documents with empty body
    API->>H: requireAuth
    H-->>API: user id from session
    API->>DB: create document with title "Untitled Document"
    DB-->>API: new document
    API-->>D: 201 with document
    D-->>U: navigate to /documents/id
    U->>API: GET /api/documents/id
    API->>DB: checkPermission (VIEWER), then find document
    API-->>U: 200 with document
```

Source: `src/app/(app)/dashboard/page.tsx`, `src/app/api/documents/route.ts`,
`src/app/api/documents/[id]/route.ts`, `src/lib/auth-helpers.ts`.

## Scenario 3: edit and autosave

Each change in the editor resets a 2 second timer. When the timer fires, the body is sent.

```mermaid
sequenceDiagram
    participant U as End user
    participant E as Editor (Tiptap)
    participant Page as Document page
    participant API as PATCH /api/documents/id
    participant DB as Database

    U->>E: type text
    E->>Page: onUpdate with HTML
    Page->>Page: reset 2 second timer
    Note over Page: no change for 2 seconds
    Page->>API: PATCH with contentHtml
    API->>DB: checkPermission (EDITOR), then update
    DB-->>API: updated document
    API-->>Page: 200
    Page-->>U: "Saved just now" label
```

If the PATCH fails, the page shows nothing: its `catch` block is empty, and the label stays as it
was (see [risk R-04](11-risks-and-technical-debt.md)).

## Scenario 4: move to trash and restore (current behaviour)

The owner's delete is a soft delete. The trash page lists the trashed documents. Restore does not
work, and permanent delete does not delete anything.

```mermaid
sequenceDiagram
    participant U as Owner
    participant T as Trash page
    participant API as /api/documents/id
    participant DB as Database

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
    U->>T: click Delete (permanent)
    T->>API: DELETE /api/documents/id?permanent=true
    API->>DB: set deletedAt to now again
    API-->>T: "Document moved to trash"
```

Source: `src/app/api/documents/[id]/route.ts` (the allowed PATCH fields are `title`, `content`,
`contentHtml` and `wordCount`; the DELETE handler does not read `permanent`),
`src/app/(app)/trash/page.tsx`. See [risk R-01](11-risks-and-technical-debt.md).
