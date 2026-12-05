---
status: accepted
date: 2026-03-19
decision-makers: project maintainers
---

# Use role-based document permissions

## Context and Problem Statement

Documents have an owner, and the owner may let other users read or change them. The schema has
an enum `PermissionRole` with the values VIEWER, COMMENTER, EDITOR and ADMIN, and a table
`document_permissions` with one row per user and document. Which model should decide who can do
what with a document?

## Decision Drivers

* One place holds the rules, so that the routes cannot disagree.
* The owner must never be locked out by a missing row.
* Roles can be compared as an ordered list.

## Considered Options

* One role per user per document, stored in `document_permissions`, with the owner checked first
* Access control lists on each document, without a role order
* Team or workspace roles

## Decision Outcome

Chosen option: "One role per user per document, stored in `document_permissions`, with the owner
checked first", because `checkPermission` in `src/lib/auth-helpers.ts` can apply one ordered rule
to every document route, and the owner check comes first.

### Consequences

* Good, because `checkPermission` is the only place that applies the rules. The GET and PATCH
  routes both call it.
* Good, because the owner check runs first, so a missing permission row cannot lock the owner out.
* Good, because the role order is a number in one place: VIEWER 0, COMMENTER 1, EDITOR 2,
  ADMIN 3.
* Bad, because no route grants a role yet. The permission rules are tested only by reading the
  code, and sharing is not possible from the app.
* Bad, because DELETE uses its own owner-only check, so the delete rule is not in
  `checkPermission`.
* Bad, because permission rows are kept when a document is soft-deleted, so a user with a row can
  still read a trashed document through GET (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md),
  risk R-02).

### Confirmation

`checkPermission` in `src/lib/auth-helpers.ts` returns the owner role first, then compares the
row's role with the minimum role. Any new document route should call `checkPermission`, or state
why it does not.

## Pros and Cons of the Options

### Access control lists on each document, without a role order

* Good, because each entry is simple to read (inferred).
* Bad, because every check needs a special case for each permission (inferred).

### Team or workspace roles

* Good, because permissions can be set once for a group of documents (inferred).
* Bad, because it needs more tables and a team user interface. No team model exists in the schema.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`src/lib/auth-helpers.ts`, `prisma/schema.prisma` (`PermissionRole`, `DocumentPermission`),
`src/app/api/documents/[id]/route.ts`. The original reasoning was not recorded; points marked
(inferred) are reconstructed.

See [arc42 §8](../02-arc42/08-crosscutting-concepts.md#authorization) for the rules in use.
