# Requirements traceability matrix

Last reviewed: 2026-12-05.

## Sources and status legend

**Sources.** Requirements come from the root `README.md` (feature list and planned stack) and `plan.md`. Requirements marked `Inferred from code` come from the code itself, because no document states them.

**Status.**

| Status | Meaning |
|--------|---------|
| Implemented | The code for the requirement is present and matches the description. Not tested by an automated test. |
| Partial | Some of the requirement is in the code. A part is missing or broken, and the gap is listed below. |
| Not implemented | The requirement is described in a document but the code is missing. |
| Unverified | Cannot be tested by reading the code. Not used in this matrix. |

Design links point to the arc42 sections in [architecture/](../architecture/README.md) and the ADRs in [adr/](../adr/README.md).

## Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Users sign in with a Google or GitHub account. | `README.md` (Authentication), Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0004](../adr/0004-use-nextauth-oauth-with-jwt-sessions.md) | `src/lib/auth.ts`, `src/app/(auth)/login/page.tsx`, `src/app/api/auth/[...nextauth]/route.ts` | None (no automated test) | Implemented |
| FR-02 | Signed-out visitors are sent to the login page when they open an app page. Signed-in users are sent from the login page to the dashboard. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [§6](../architecture/06-runtime-view.md) | `src/middleware.ts` | None (no automated test) | Implemented |
| FR-03 | Users sign out from the user menu. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `src/components/layout/UserMenu.tsx` | None (no automated test) | Implemented |
| FR-04 | Users create a new document. A blank title becomes "Untitled Document". | `README.md` (Dashboard), Inferred from code | [§6](../architecture/06-runtime-view.md), [§5](../architecture/05-building-block-view.md) | `src/app/api/documents/route.ts`, `src/app/(app)/dashboard/page.tsx` | None (no automated test) | Implemented |
| FR-05 | Users list documents they own or can access, with search, sort and paging. | `README.md` (Dashboard: listing, search), Inferred from code | [§5](../architecture/05-building-block-view.md) | `src/app/api/documents/route.ts` | None (no automated test) | Partial: the API supports `q`, `sort` and `page`, but the dashboard sends none of them and has no search control. |
| FR-06 | Users open a document when they have at least the viewer role. | Inferred from code | [§6](../architecture/06-runtime-view.md), [ADR-0006](../adr/0006-role-based-document-permissions.md) | `src/app/api/documents/[id]/route.ts`, `src/app/(app)/documents/[id]/page.tsx` | None (no automated test) | Implemented |
| FR-07 | Users edit the title and body of a document. The body is saved automatically after 2 seconds without changes. | `README.md` (Rich Text Editing), Inferred from code | [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-store-editor-content-as-html-with-autosave.md) | `src/app/(app)/documents/[id]/page.tsx`, `src/components/editor/Editor.tsx` | None (no automated test) | Implemented |
| FR-08 | Users format text with headings, lists, tables, task lists, code blocks, links, highlight, colour and alignment. | `README.md` (Rich Text Editing) | [§5](../architecture/05-building-block-view.md) | `src/components/editor/extensions/index.ts`, `src/components/editor/EditorToolbar.tsx` | None (no automated test) | Implemented |
| FR-09 | Access is granted by role: viewer, commenter, editor, admin, and owner. Each route checks the minimum role. | `README.md` (Sharing and Permissions) | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0006](../adr/0006-role-based-document-permissions.md) | `src/lib/auth-helpers.ts`, `prisma/schema.prisma` | None (no automated test) | Partial: the checks exist, but no route or page grants a role (see FR-10). |
| FR-10 | Owners share a document with other users by granting a role. | `README.md` (Sharing and Permissions, share dialog) | [§11](../architecture/11-risks-and-technical-debt.md), [ADR-0006](../adr/0006-role-based-document-permissions.md) | `src/lib/auth-helpers.ts` (reads `document_permissions` only) | None (no automated test) | Not implemented |
| FR-11 | Owners move a document to the trash. | Inferred from code | [§6](../architecture/06-runtime-view.md) | `src/app/api/documents/[id]/route.ts` (DELETE) | None (no automated test) | Partial: the API soft-deletes, but no list or editor control calls DELETE. |
| FR-12 | Owners restore a trashed document. | Inferred from code (trash page) | [§6](../architecture/06-runtime-view.md), [§11](../architecture/11-risks-and-technical-debt.md) | `src/app/(app)/trash/page.tsx`, `src/app/api/documents/[id]/route.ts` (PATCH) | None (no automated test) | Partial: the trash page sends a restore request, and the API rejects it with 400 because `deletedAt` is not an allowed field (risk R-01). |
| FR-13 | Users see their trashed documents on the trash page. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `src/app/(app)/trash/page.tsx`, `src/app/api/documents/route.ts` (`deleted=true`) | None (no automated test) | Implemented |
| FR-14 | Owners permanently delete a trashed document. | Inferred from code (trash page) | [§11](../architecture/11-risks-and-technical-debt.md) | `src/app/(app)/trash/page.tsx` (sends `?permanent=true`). The DELETE handler ignores the parameter. | None (no automated test) | Not implemented |
| FR-15 | Users see version history and restore an earlier version. | `README.md` (Version History) | [§3](../architecture/03-context-and-scope.md), [§5](../architecture/05-building-block-view.md) | `prisma/schema.prisma` (model `DocumentVersion` only) | None (no automated test) | Not implemented |
| FR-16 | Users comment on and suggest changes to a document. | `README.md` (Comments and Suggestions) | [§5](../architecture/05-building-block-view.md) | `prisma/schema.prisma` (model `Comment` only) | None (no automated test) | Not implemented |
| FR-17 | Users export a document to PDF and DOCX. | `README.md` (Export), `plan.md` | [§5](../architecture/05-building-block-view.md) | None in code. The dependencies for export are not in `package.json`. | None (no automated test) | Not implemented |
| FR-18 | Several users edit the same document in real time, with live cursors. | `README.md` (Real-Time Collaboration), `plan.md` | [ADR-0005](../adr/0005-store-editor-content-as-html-with-autosave.md) | None in code. No Yjs or Hocuspocus dependency. | None (no automated test) | Not implemented |
| FR-19 | Users edit offline and sync when the connection returns. | `README.md` (Offline Support) | [ADR-0005](../adr/0005-store-editor-content-as-html-with-autosave.md) | None in code. | None (no automated test) | Not implemented |
| FR-20 | The sidebar links to All Documents, Dashboard and Trash. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `src/components/layout/Sidebar.tsx` | None (no automated test) | Partial: the "All Documents" link goes to `/documents`, which has no page. |

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | The JSON API returns 401 to requests without a signed-in user. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [§10](../architecture/10-quality-requirements.md) (QS-01) | `src/lib/auth-helpers.ts`, `src/app/api/documents/route.ts` | None (no automated test) | Implemented |
| NFR-02 | Every document route checks permission on the server and returns 403 when the check fails. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [§10](../architecture/10-quality-requirements.md) (QS-02, QS-03) | `src/app/api/documents/[id]/route.ts` | None (no automated test) | Implemented |
| NFR-03 | Input is checked on the server: trimmed titles, non-negative `wordCount`, allowed sort fields. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `src/app/api/documents/route.ts`, `src/app/api/documents/[id]/route.ts` | None (no automated test) | Implemented |
| NFR-04 | The database keeps data consistent: owner, permission and comment rows are deleted with their parent, and a user has one permission per document. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0003](../adr/0003-use-postgresql-with-prisma.md) | `prisma/schema.prisma` | None (no automated test) | Implemented |
| NFR-05 | List requests are paged, with at most 100 documents per page. | Inferred from code | [§10](../architecture/10-quality-requirements.md) (QS-06) | `src/app/api/documents/route.ts` | None (no automated test) | Implemented |
| NFR-06 | The code is covered by automated tests (unit, route and end-to-end). | `README.md` (Testing), `plan.md` | [§10](../architecture/10-quality-requirements.md) (QS-09) | None. No test files or test configuration exist. | None (no automated test) | Not implemented |
| NFR-07 | A failed save is shown to the user. | Inferred from code | [§6](../architecture/06-runtime-view.md) (Scenario 3), [§10](../architecture/10-quality-requirements.md) (QS-08) | `src/app/(app)/documents/[id]/page.tsx` | None (no automated test) | Partial: the save status shows "Saved" on success, but failures are silent (risk R-04). |
| NFR-08 | The local services start with one command. | `README.md` (Installation), Inferred from code | [§7](../architecture/07-deployment-view.md) | `docker-compose.yml` | None (no automated test) | Partial: PostgreSQL starts. Redis starts but is not used by the code. The app itself has no container definition. |
| NFR-09 | Secrets and connection strings come from environment variables and are not stored in code. | `.env.example`, Inferred from code | [§7](../architecture/07-deployment-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `src/lib/auth.ts`, `src/lib/prisma.ts`, `.env.example` | None (no automated test) | Partial: the code reads environment variables, but `.gitignore` does not ignore a plain `.env` file (risk R-06). |

## Coverage summary

| Measure | Count |
|---------|-------|
| Functional requirements (FR) | 20 |
| Non-functional requirements (NFR) | 9 |
| Total requirements | 29 |
| Requirements with an automated test | 0 |

By status:

| Status | FR | NFR | Total |
|--------|----|-----|-------|
| Implemented | 8 | 5 | 13 |
| Partial | 5 | 3 | 8 |
| Not implemented | 7 | 1 | 8 |

Partial or not implemented: 16 of 29 (8 partial, 8 not implemented).

## Gaps

### Requirements without an automated test
All 29 requirements have no automated test, because the repository has no test files (risk R-05).

### Documented features missing from the code
- FR-10 Sharing with other users.
- FR-14 Permanent delete from the trash.
- FR-15 Version history.
- FR-16 Comments and suggestions.
- FR-17 Export to PDF and DOCX.
- FR-18 Real-time collaboration.
- FR-19 Offline editing.
- NFR-06 Automated tests.

### Broken or partial behaviour
- FR-12 Restore fails with 400 (risk R-01).
- FR-11 No control in the dashboard or the editor calls the soft delete. The only UI call to DELETE is on the trash page, which sends the permanent-delete request.
- FR-20 The "All Documents" link has no page (risk R-12).
- NFR-07 Save failures are silent (risk R-04).
- NFR-09 A plain env file is not ignored by git (risk R-06).
