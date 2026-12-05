# ADR-0006: Use role-based document permissions

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the earliest dated evidence is not in the repository.

## Context
Documents have an owner, and the owner may let other users read or edit them. The schema has an enum `PermissionRole` with VIEWER, COMMENTER, EDITOR and ADMIN, and a table `document_permissions` with one row per user and document. The helper `checkPermission` in `src/lib/auth-helpers.ts` reads these rows. No route writes them yet (see [R-03](../architecture/11-risks-and-technical-debt.md)).

## Decision
We use one role per user per document, stored in `document_permissions`. Roles are ordered VIEWER, COMMENTER, EDITOR, ADMIN. The document owner always has full access and is checked first. `checkPermission` is the only place that applies the rules.

## Alternatives Considered
### Alternative 1: Access control lists on each document (no role order)
- **Pros**: Simple to read.
- **Cons**: Each check needs a special case for each permission.
- **Why not**: The repository does not say (inferred). The code uses one numeric order.

### Alternative 2: Team or workspace roles
- **Pros**: Permissions are set once for a group of documents.
- **Cons**: More tables and a team UI.
- **Why not**: The repository does not say (inferred). No team model exists in the schema.

## Consequences
### Positive
- One function holds the rules, so the routes cannot disagree.
- The owner check is first, so the owner cannot be locked out by a missing row.
- The order of roles is a number in one place.

### Negative
- There is no way to grant a role from the app yet, so the permission rules are only tested by reading the code.
- DELETE uses its own owner-only check, so the rule for delete is not in `checkPermission`.

### Risks
- Permission rows are kept when a document is soft-deleted, so users with a row can still read a trashed document (see [R-02](../architecture/11-risks-and-technical-debt.md)). Rows are removed only when the document or user row is hard-deleted.
