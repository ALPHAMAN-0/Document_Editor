# 8. Crosscutting concepts

This section describes the concepts that cut across the code. Each one is only here because the
code has it.

## Authentication

- Sign-in uses next-auth v4 with the Google and GitHub providers (`src/lib/auth.ts`).
- The adapter is `PrismaAdapter(prisma)` from `@auth/prisma-adapter`. Users, accounts, sessions
  and verification tokens are stored in the `users`, `accounts`, `sessions` and
  `verification_tokens` tables.
- Sessions use the JWT strategy (`session.strategy: "jwt"`). The JWT callback stores `user.id` in
  the token, and the session callback copies it to `session.user.id`. The type is declared in
  `src/types/next-auth.d.ts`.
- The sign-in page is `/login` (`pages.signIn`). The login page offers Google and GitHub.
- Sign-out is called from `src/components/layout/UserMenu.tsx`.

## Route protection

- `src/middleware.ts` reads the JWT with `getToken`. It redirects signed-out users from
  `/dashboard`, `/documents`, `/settings` and `/trash` to `/login?callbackUrl=...`. It redirects
  signed-in users from `/login` to `/dashboard`.
- `/settings` is protected, but no page exists for it.
- `/api/*` is not in the middleware matcher. The API handlers check the session themselves with
  `requireAuth`, so the API does not rely on the middleware.

## Authorization

- `checkPermission(userId, documentId, minimumRole)` in `src/lib/auth-helpers.ts` is the only
  permission check for documents, apart from the owner check inside DELETE.
- Order: the owner always passes (role `OWNER`). Otherwise the row in `document_permissions` is
  read, and its role is compared with the minimum role. The values are `VIEWER` 0, `COMMENTER` 1,
  `EDITOR` 2 and `ADMIN` 3.
- GET on a document needs `VIEWER`. PATCH needs `EDITOR`. DELETE needs the owner, and that check is
  written inline in the route.
- The `document_permissions` table is read but never written by any route
  (see [RTM](../05-rtm/README.md) FR-10).

## Validation

Manual checks in the route handlers. No schema validation library is in `package.json`.

- The title is trimmed. An empty title on PATCH returns 400.
- `wordCount` must parse as a non-negative integer, or PATCH returns 400.
- Only the fields `title`, `content`, `contentHtml` and `wordCount` are written from a PATCH body.
  Other fields are ignored. A body with none of these fields returns 400.
- The list limit is 1 to 100, with a default of 20. The page is at least 1.
- The sort field is limited to `updatedAt`, `createdAt` and `title`. Any other value falls back to
  `updatedAt`.

## Error handling

- Each handler wraps its work in `try`/`catch`.
- An error with the message `Unauthorized` returns 401 with `{ "error": "Unauthorized" }`.
- Any other error logs with `console.error` and returns 500 with `{ "error": "Internal server error" }`.
- DELETE returns 404 for a missing document. GET and PATCH return 403 for a missing document too,
  because `checkPermission` reports "not allowed" when the document does not exist. The 404 branch
  in GET is therefore not reached.
- A malformed JSON body in PATCH makes `request.json()` throw, and the outer `catch` returns 500,
  not 400 (see [risk R-13](11-risks-and-technical-debt.md)).

## Persistence

- One Prisma client, cached on `globalThis` outside production (`src/lib/prisma.ts`).
- Soft delete: DELETE sets `deletedAt`. Lists filter with `deletedAt: null`, or `not: null` for the
  trash view. Single-document reads do not filter on `deletedAt`
  (see [risk R-02](11-risks-and-technical-debt.md)).
- Foreign keys use `onDelete: Cascade`. Deleting a user removes their documents, permissions,
  comments, accounts and sessions (`prisma/schema.prisma`).
- The document body is stored as HTML in `documents.contentHtml`. The `documents.content` column is
  written as an empty string on create and is not updated by the UI.
- `updatedAt` columns use Prisma `@updatedAt`.

## Logging

Only `console.error` calls in the route handlers. No structured logging or log levels are in the
code.

## Styling and theming

Tailwind CSS v4 with CSS variables such as `--background`, `--primary` and `--foreground` in
`src/app/globals.css`. Components use the variables in arbitrary-value class names.

## Internationalisation

Not applicable: all UI strings are in English inside the components, and no i18n library is in
`package.json`.

## Real-time and offline

Not applicable in the code: no Yjs, Hocuspocus or IndexedDB dependency is present. See
[ADR-0005](../04-adr/0005-store-editor-content-as-html-with-autosave.md).

**Evidence:** `src/lib/auth.ts`, `src/lib/auth-helpers.ts`, `src/middleware.ts`,
`src/app/api/documents/route.ts`, `src/app/api/documents/[id]/route.ts`, `src/lib/prisma.ts`,
`prisma/schema.prisma`, `src/components/layout/UserMenu.tsx`, `src/app/globals.css`
