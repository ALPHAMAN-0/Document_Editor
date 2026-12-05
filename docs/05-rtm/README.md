# Requirements Traceability Matrix

Requirements come from the root `README.md` (feature list and planned stack) and `plan.md`. Requirements
marked `Inferred from code` come from the code itself, because no document states them. This matrix was
traced against commit `93b5afd` on 2026-12-06. The rows keep the IDs of the 2026-12-05 matrix.

**Status legend:** `Implemented` (code exists and does what the requirement says) ·
`Partial` (some of it exists) · `Not implemented` (stated but missing in code) ·
`Unverified` (code exists, but reading it cannot tell whether it works) · `Removed`
(dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Users sign in with a Google or GitHub account. | `README.md` (Authentication), Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#authentication), [ADR-0004](../04-adr/0004-use-nextauth-oauth-with-jwt-sessions.md) | `src/lib/auth.ts`, `src/app/(auth)/login/page.tsx`, `src/app/api/auth/[...nextauth]/route.ts` | None (no automated test) | Implemented |
| FR-02 | Signed-out visitors are sent to the login page when they open an app page. Signed-in users are sent from the login page to the dashboard. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#route-protection), [§6](../02-arc42/06-runtime-view.md) | `src/middleware.ts` | None (no automated test) | Implemented |
| FR-03 | Users sign out from the user menu. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `src/components/layout/UserMenu.tsx` | None (no automated test) | Implemented |
| FR-04 | Users create a new document. A blank title becomes "Untitled Document". | `README.md` (Dashboard), Inferred from code | [§6](../02-arc42/06-runtime-view.md), [§5](../02-arc42/05-building-block-view.md) | `src/app/api/documents/route.ts`, `src/app/(app)/dashboard/page.tsx` | None (no automated test) | Implemented |
| FR-05 | Users list documents they own or can access, with search, sort and paging. | `README.md` (Dashboard: listing, search), Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `src/app/api/documents/route.ts` | None (no automated test) | Partial |
| FR-06 | Users open a document when they have at least the viewer role. | Inferred from code | [§6](../02-arc42/06-runtime-view.md), [ADR-0006](../04-adr/0006-role-based-document-permissions.md) | `src/app/api/documents/[id]/route.ts`, `src/app/(app)/documents/[id]/page.tsx` | None (no automated test) | Implemented |
| FR-07 | Users edit the title and body of a document. The body is saved automatically 2 seconds after the last change. | `README.md` (Rich Text Editing), Inferred from code | [§6](../02-arc42/06-runtime-view.md), [ADR-0005](../04-adr/0005-store-editor-content-as-html-with-autosave.md) | `src/app/(app)/documents/[id]/page.tsx`, `src/components/editor/Editor.tsx` | None (no automated test) | Implemented |
| FR-08 | Users format text with headings, lists, tables, task lists, block quotes, code blocks, highlight, text colour and alignment, and insert images from a URL. | `README.md` (Rich Text Editing) | [§5](../02-arc42/05-building-block-view.md), [ADR-0007](../04-adr/0007-use-tiptap-for-rich-text-editing.md) | `src/components/editor/extensions/index.ts`, `src/components/editor/EditorToolbar.tsx` | None (no automated test) | Implemented |
| FR-09 | Access is granted by role: viewer, commenter, editor, admin, and owner. Each route checks the minimum role. | `README.md` (Sharing and Permissions) | [§8](../02-arc42/08-crosscutting-concepts.md#authorization), [ADR-0006](../04-adr/0006-role-based-document-permissions.md) | `src/lib/auth-helpers.ts`, `prisma/schema.prisma` | None (no automated test) | Partial |
| FR-10 | Owners share a document with other users by granting a role. | `README.md` (Sharing and Permissions, share dialog) | [§11](../02-arc42/11-risks-and-technical-debt.md), [ADR-0006](../04-adr/0006-role-based-document-permissions.md) | `src/lib/auth-helpers.ts` (reads `document_permissions` only) | None (no automated test) | Not implemented |
| FR-11 | Owners move a document to the trash. | Inferred from code | [§6](../02-arc42/06-runtime-view.md) | `src/app/api/documents/[id]/route.ts` (DELETE) | None (no automated test) | Partial |
| FR-12 | Owners restore a trashed document. | Inferred from code (trash page) | [§6](../02-arc42/06-runtime-view.md), [§11](../02-arc42/11-risks-and-technical-debt.md) | `src/app/(app)/trash/page.tsx`, `src/app/api/documents/[id]/route.ts` (PATCH) | None (no automated test) | Partial |
| FR-13 | Users see their trashed documents on the trash page. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `src/app/(app)/trash/page.tsx`, `src/app/api/documents/route.ts` (`deleted=true`) | None (no automated test) | Implemented |
| FR-14 | Owners permanently delete a trashed document. | Inferred from code (trash page) | [§11](../02-arc42/11-risks-and-technical-debt.md) | `src/app/(app)/trash/page.tsx` (sends `?permanent=true`). The DELETE handler ignores the parameter. | None (no automated test) | Not implemented |
| FR-15 | Users see version history and restore an earlier version. | `README.md` (Version History) | [§3](../02-arc42/03-context-and-scope.md), [§5](../02-arc42/05-building-block-view.md) | `prisma/schema.prisma` (model `DocumentVersion` only) | None (no automated test) | Not implemented |
| FR-16 | Users comment on and suggest changes to a document. | `README.md` (Comments and Suggestions) | [§5](../02-arc42/05-building-block-view.md), [C4 Level 4](../03-c4-model/04-code.md) | `prisma/schema.prisma` (model `Comment` only) | None (no automated test) | Not implemented |
| FR-17 | Users export a document to PDF and DOCX. | `README.md` (Export), `plan.md` | [§5](../02-arc42/05-building-block-view.md) | None in code. The export dependencies are not in `package.json`. | None (no automated test) | Not implemented |
| FR-18 | Several users edit the same document in real time, with live cursors. | `README.md` (Real-Time Collaboration), `plan.md` | [ADR-0005](../04-adr/0005-store-editor-content-as-html-with-autosave.md) | None in code. No Yjs or Hocuspocus dependency. | None (no automated test) | Not implemented |
| FR-19 | Users edit offline and sync when the connection returns. | `README.md` (Offline Support) | [ADR-0005](../04-adr/0005-store-editor-content-as-html-with-autosave.md) | None in code. | None (no automated test) | Not implemented |
| FR-20 | The sidebar links to All Documents, Dashboard and Trash. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `src/components/layout/Sidebar.tsx` | None (no automated test) | Partial |
| FR-21 | Users see whether a document is being saved, or when it was last saved. | Inferred from code | [§6](../02-arc42/06-runtime-view.md) (Scenario 3), [§4](../02-arc42/04-solution-strategy.md) | `src/app/(app)/documents/[id]/page.tsx`, `src/stores/editor-store.ts` | None (no automated test) | Implemented |
| FR-22 | Users see a "Document not found" message when a document does not exist or they may not open it. | Inferred from code | [§6](../02-arc42/06-runtime-view.md) (Scenario 2) | `src/app/(app)/documents/[id]/page.tsx`, `src/app/api/documents/[id]/route.ts` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | The JSON API returns 401 to requests without a signed-in user. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#error-handling), [§10](../02-arc42/10-quality-requirements.md) (QS-01) | `src/lib/auth-helpers.ts`, `src/app/api/documents/route.ts` | None (no automated test) | Implemented |
| NFR-02 | Every document route checks permission on the server and returns 403 when the check fails. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#authorization), [§10](../02-arc42/10-quality-requirements.md) (QS-02, QS-03) | `src/app/api/documents/[id]/route.ts` | None (no automated test) | Implemented |
| NFR-03 | Input is checked on the server: trimmed titles, non-negative `wordCount`, allowed sort fields. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#validation) | `src/app/api/documents/route.ts`, `src/app/api/documents/[id]/route.ts` | None (no automated test) | Implemented |
| NFR-04 | The database keeps data consistent: owner, permission and comment rows are deleted with their parent, and a user has one permission per document. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#persistence), [ADR-0003](../04-adr/0003-use-postgresql-with-prisma.md) | `prisma/schema.prisma` | None (no automated test) | Implemented |
| NFR-05 | List requests are paged, with at most 100 documents per page. | Inferred from code | [§10](../02-arc42/10-quality-requirements.md) (QS-06) | `src/app/api/documents/route.ts` | None (no automated test) | Implemented |
| NFR-06 | The code is covered by automated tests (unit, route and end-to-end). | `README.md` (Testing), `plan.md` | [§10](../02-arc42/10-quality-requirements.md) (QS-09) | None. No test files or test configuration exist. | None (no automated test) | Not implemented |
| NFR-07 | A failed save is shown to the user. | Inferred from code | [§6](../02-arc42/06-runtime-view.md) (Scenario 3), [§10](../02-arc42/10-quality-requirements.md) (QS-08) | `src/app/(app)/documents/[id]/page.tsx` | None (no automated test) | Partial |
| NFR-08 | The local services start with one command. | `README.md` (Installation), Inferred from code | [§7](../02-arc42/07-deployment-view.md) | `docker-compose.yml` | None (no automated test) | Partial |
| NFR-09 | Secrets and connection strings come from environment variables and are not stored in code. | `.env.example`, Inferred from code | [§7](../02-arc42/07-deployment-view.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `src/lib/auth.ts`, `src/lib/prisma.ts`, `.env.example` | None (no automated test) | Partial |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 31 (22 FR, 9 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 15 / 8 / 8 / 0 / 0 |

## Gaps

- **No automated test:** all 31 requirements (no test files exist; risk R-05).
- **Stated but not implemented:** FR-10 (sharing), FR-14 (permanent delete), FR-15 (version history),
  FR-16 (comments and suggestions), FR-17 (export), FR-18 (real-time collaboration), FR-19 (offline
  editing), NFR-06 (automated tests).
- **Partial or broken:**
  - FR-05: the API supports `q`, `sort` and `page`, but the dashboard sends none of them and has no
    search control (risk R-14).
  - FR-09: the permission checks exist, but no route or page grants a role (see FR-10).
  - FR-11: the API soft-deletes, but no list or editor control calls DELETE for this purpose.
  - FR-12: the trash page sends a restore request, and the API rejects it with 400 because `deletedAt`
    is not an allowed field (risk R-01).
  - FR-20: the "All Documents" link goes to `/documents`, which has no page (risk R-12).
  - NFR-07: the save status shows "Saved" on success, but failures are silent (risk R-04).
  - NFR-08: PostgreSQL starts. Redis starts but is not used by the code. The app has no container
    definition.
  - NFR-09: the code reads environment variables, but `.gitignore` does not ignore a plain `.env`
    file (risk R-06). The development database password is in `docker-compose.yml` (risk R-15).

## New rows in this update

- FR-21 and FR-22 were added on 2026-12-06 for behaviour in the editor page that the 2026-12-05
  matrix did not list. No ID was renumbered or reused.
