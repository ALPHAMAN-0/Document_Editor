---
status: accepted
date: 2026-03-19
decision-makers: project maintainers
---

# Use PostgreSQL with Prisma

## Context and Problem Statement

The app stores users, documents, document versions, permissions and comments. Documents belong
to users, and a user can hold only one permission row per document. The schema uses foreign keys
and cascading deletes. Which data store and access layer should it use?

## Decision Drivers

* Relational data with foreign keys and unique constraints.
* Typed queries from TypeScript.
* Schema changes tracked as migrations.

## Considered Options

* PostgreSQL with Prisma
* MongoDB or another document store
* PostgreSQL with raw SQL through the `pg` driver

## Decision Outcome

Chosen option: "PostgreSQL with Prisma", because the data is relational, and Prisma gives typed
queries and a schema file that defines the tables.

### Consequences

* Good, because PostgreSQL enforces foreign keys, cascades and the unique key on
  `(documentId, userId)` in `document_permissions` (`prisma/schema.prisma`).
* Good, because queries are type-checked against the generated Prisma client, and the
  `PermissionRole` enum is generated into it and used in `src/lib/auth-helpers.ts`.
* Bad, because there is no `prisma/migrations/` folder yet. Schema changes are applied with
  `npm run db:push`, so there is no migration history.
* Bad, because complex reporting queries would need raw SQL through `prisma.$queryRaw`
  (inferred; no such query exists yet).

### Confirmation

`prisma/schema.prisma` sets `provider = "postgresql"`, and `@prisma/client` is listed in
`package.json`. The only place that creates a `PrismaClient` is `src/lib/prisma.ts`, and the route
handlers and helpers import the client from there.

## Pros and Cons of the Options

### MongoDB or another document store

* Good, because documents map to JSON without a fixed schema (inferred).
* Bad, because permission and comment lookups need joins that a document store makes awkward
  (inferred).

### PostgreSQL with raw SQL through `pg`

* Good, because there is no ORM layer (inferred).
* Bad, because the types and the query code are written by hand (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`prisma/schema.prisma`, `docker-compose.yml` (`postgres:15-alpine`), `src/lib/prisma.ts`,
`package.json`. The original reasoning was not recorded; points marked (inferred) are
reconstructed.

Without migrations, the database can drift from the Prisma file. See
[arc42 §7](../02-arc42/07-deployment-view.md).
