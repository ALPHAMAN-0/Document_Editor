# ADR-0003: Use PostgreSQL with Prisma

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the earliest dated evidence is not in the repository.

## Context
The app stores users, documents, versions of documents, permissions and comments. Documents must belong to users, and permissions must be unique per user and document. The schema uses foreign keys and cascades. `prisma/schema.prisma` sets the provider to `postgresql`. `docker-compose.yml` runs `postgres:15-alpine`.

## Decision
We store all data in PostgreSQL and access it through the Prisma client, which is defined in `prisma/schema.prisma` and created once in `src/lib/prisma.ts`.

## Alternatives Considered
### Alternative 1: MongoDB or another document store
- **Pros**: Documents map to JSON without a schema.
- **Cons**: Joins for permissions and comments need extra code. Fewer guarantees for foreign keys.
- **Why not**: The repository does not say (inferred). The schema uses relations and unique keys.

### Alternative 2: Raw SQL with the `pg` driver
- **Pros**: No ORM layer. Full control of queries.
- **Cons**: Types written by hand. More code for each query.
- **Why not**: The repository does not say (inferred). Prisma is used for the schema and the client.

## Consequences
### Positive
- Relations, cascades and unique constraints are enforced by PostgreSQL.
- Typed queries. Enum `PermissionRole` is generated into the client and used in `src/lib/auth-helpers.ts`.

### Negative
- Schema changes need `npm run db:push` or `npm run db:migrate`. The repository has no migrations yet (there is no prisma migrations folder).

### Risks
- Without migrations, the production schema can drift from the Prisma file. Add migrations before the first production deploy (inferred).
