# 8. Crosscutting concepts

## Authentication

- Sign-in uses next-auth v4 with the Google and GitHub providers (`src/lib/auth.ts`).
- The adapter is `PrismaAdapter(prisma)` from `@auth/prisma-adapter`. Users, accounts and sessions are stored in the `users`, `accounts`, `sessions` and `verification_tokens` tables.
- Sessions use the JWT strategy (`session.strategy: "jwt"`). The JWT callback stores `user.id` in the token, and the session callback copies it to `session.user.id`. The type is declared in `src/types/next-auth.d.ts`.
- Sign-in page is `/login` (`pages.signIn`).
- Sign-out is called from `src/components/layout/UserMenu.tsx`.

## Route protection

- `src/middleware.ts` checks the JWT with `getToken`. It redirects unsigned users from `/dashboard`, `/documents`, `/settings` and `/trash` to `/login?callbackUrl=...`. It redirects signed-in users from `/login` to `/dashboard`.
- `/api/*` is not in the middleware matcher. API handlers check the session themselves with `requireAuth`.

## Authorization

- `checkPermission(userId, documentId, minimumRole)` in `src/lib/auth-helpers.ts` is the only permission check.
- Order: the owner always passes (role `OWNER`). Otherwise the row in `document_permissions` is read and its role is compared with the minimum: `VIEWER` 0, `COMMENTER` 1, `EDITOR` 2, `ADMIN` 3.
- GET on a document needs `VIEWER`. PATCH needs `EDITOR`. DELETE needs the owner (checked inline in the route).
- The `document_permissions` table is read but never written by any route (see [FR-10](../requirements/traceability-matrix.md)).

## Validation

Manual checks in the route handlers. There is no schema validation library in `package.json`.

- Title is trimmed. An empty title on PATCH returns 400.
- `wordCount` must parse as a non-negative integer.
- Only the fields `title`, `content`, `contentHtml` and `wordCount` are written from a PATCH body. Other fields are ignored.
- List limit is 1 to 100, default 20. Page is at least 1.
- Sort is limited to `updatedAt`, `createdAt` and `title`.

## Error handling

- Each handler wraps its work in `try`/`catch`.
- An error with the message `Unauthorized` returns 401 with `{ "error": "Unauthorized" }`.
- Any other error logs with `console.error` and returns 500 with `{ "error": "Internal server error" }`.
- Missing documents return 404. Missing permission returns 403.
- The PATCH handler calls `request.json()` outside its own `try` check, so malformed JSON returns 500, not 400 (see [risk R-13](11-risks-and-technical-debt.md)).

## Persistence

- One Prisma client, cached on `globalThis` outside production (`src/lib/prisma.ts`).
- Soft delete: DELETE sets `deletedAt`. Lists filter with `deletedAt: null`, or `not: null` for the trash view. Single-document reads do not filter on `deletedAt` (see [risk R-02](11-risks-and-technical-debt.md)).
- Foreign keys use `onDelete: Cascade`. Deleting a user removes their documents, permissions, comments and sessions (`prisma/schema.prisma`).
- The document body is stored as HTML in `documents.contentHtml`. The `documents.content` column is written as an empty string on create and is not updated by the UI.
- `updatedAt` columns use Prisma `@updatedAt`.

## Logging

Only `console.error` calls in route handlers. No structured logging or log levels are in the code.

## Styling and theming

Tailwind CSS v4 with CSS variables such as `--background`, `--primary` and `--foreground` in `src/app/globals.css`. Components use the variables in arbitrary-value class names.

## Internationalisation

Not applicable: all UI strings are in English inside the components. No i18n library is in `package.json`.

## Real-time and offline

Not applicable in the code: no Yjs, Hocuspocus or IndexedDB dependency is present. See [ADR-0005](../adr/0005-store-editor-content-as-html-with-autosave.md).
