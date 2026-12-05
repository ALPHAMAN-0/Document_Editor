# 4. Solution strategy

| Area | Choice | Why | Decision record |
|------|--------|-----|-----------------|
| Framework and routing | Next.js App Router with route groups | Pages and REST route handlers in one project (inferred) | [ADR-0002](../adr/0002-use-nextjs-app-router.md) |
| Data store and access | PostgreSQL through Prisma | Relational data with foreign keys and unique constraints | [ADR-0003](../adr/0003-use-postgresql-with-prisma.md) |
| Authentication | next-auth v4 with Google and GitHub, Prisma adapter, JWT sessions | Managed OAuth flow, no password storage | [ADR-0004](../adr/0004-use-nextauth-oauth-with-jwt-sessions.md) |
| Editor content | Tiptap editor. Body saved as HTML with a 2 second autosave. | Simple persistence for a single-user editor | [ADR-0005](../adr/0005-store-editor-content-as-html-with-autosave.md) |
| Authorization | Role table `DocumentPermission` and a `checkPermission` helper, with owner override | One place for the rules, and the same rules on every route | [ADR-0006](../adr/0006-role-based-document-permissions.md) |
| Client state | Zustand store for save status only | Small shared state for "Saving..." and "Saved" labels (`src/stores/editor-store.ts`) | Not recorded as an ADR: small and local |
| Styling | Tailwind CSS v4 with CSS variables | Theme colours in one CSS file (`src/app/globals.css`) | Not recorded as an ADR: no alternatives visible |
| Deletion | Soft delete with `deletedAt` | Recovery from the trash list (`src/app/api/documents/[id]/route.ts`) | Not recorded as an ADR: restore is broken (see [section 11](11-risks-and-technical-debt.md)) |

## Planned but not adopted

The root `README.md` and `plan.md` plan a real-time design with Yjs and a separate Hocuspocus WebSocket server. The code has no Yjs or Hocuspocus dependency and no `collab-server/` folder. This is why ADR-0005 records the current approach, and the Yjs option is listed there as an alternative.
