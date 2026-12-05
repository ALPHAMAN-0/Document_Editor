# 4. Solution strategy

This section lists the main technical choices and how they meet the quality goals in
[section 1](01-introduction-and-goals.md).

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Pages and REST endpoints in one project | Next.js 16 App Router with route groups, TypeScript, React 19 | [ADR-0002](../04-adr/0002-use-nextjs-app-router.md) |
| Store relational data with integrity | PostgreSQL 15 through the Prisma 6 client; foreign keys, cascades and unique keys in the schema | [ADR-0003](../04-adr/0003-use-postgresql-with-prisma.md) |
| Sign in without storing passwords | next-auth v4 with Google and GitHub, the Prisma adapter, JWT sessions | [ADR-0004](../04-adr/0004-use-nextauth-oauth-with-jwt-sessions.md) |
| Save the document body simply | Body stored as HTML in `contentHtml`, saved 2 seconds after the last change | [ADR-0005](../04-adr/0005-store-editor-content-as-html-with-autosave.md) |
| Allow only the right users to read and change | Role table `document_permissions`, the `checkPermission` helper, and an owner override | [ADR-0006](../04-adr/0006-role-based-document-permissions.md) |
| Rich-text editing | Tiptap 3 with extensions in one file | [ADR-0007](../04-adr/0007-use-tiptap-for-rich-text-editing.md) |
| Keep the work recoverable (quality goal 3) | Soft delete with `deletedAt`, and a trash list | Not recorded as an ADR: small, and restore does not work yet (see [section 11](11-risks-and-technical-debt.md), R-01) |
| Show save state | Zustand store with `isSaving` and `lastSavedAt` (`src/stores/editor-store.ts`) | Not recorded as an ADR: small and local |
| Styling | Tailwind CSS v4 with CSS variables in `src/app/globals.css` | Not recorded as an ADR: no alternatives are visible in the repository |

## Decomposition

The app is one deployable Next.js project. The browser code and the server code share types and
the `@/` alias. The database is the only other process that the app depends on in the code.

## How the quality goals are met

- Security (goal 1): every document route runs a server-side check (`requireAuth`, then
  `checkPermission` or the owner check). The middleware only redirects; it is not the security
  boundary for the API (see [section 8](08-crosscutting-concepts.md#route-protection)).
- Reliability (goals 2 and 3): autosave sends the body after each pause in typing, and soft delete
  keeps the row. Save failures are silent and restore is broken, so these goals are only partly met.
- Usability (goal 4): Docker Compose starts the database with one command.

## Deployment approach

Local development uses `npm run dev` with a PostgreSQL container from Docker Compose. Production
hosting is not in the repository. See [section 7](07-deployment-view.md).

## Planned but not adopted

The root `README.md` and `plan.md` plan a real-time design with Yjs and a separate Hocuspocus
WebSocket server. The code has no Yjs or Hocuspocus dependency and no `collab-server/` folder.
[ADR-0005](../04-adr/0005-store-editor-content-as-html-with-autosave.md) records the current
approach, and lists the Yjs option as an alternative.

**Evidence:** `package.json`, `src/lib/auth.ts`, `src/lib/auth-helpers.ts`, `src/stores/editor-store.ts`,
`src/app/api/documents/[id]/route.ts`, `docker-compose.yml`, `plan.md`
