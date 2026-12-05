# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
    Q["Quality"]
    Q --> Sec["Security"]
    Q --> Rel["Reliability"]
    Q --> Perf["Performance"]
    Q --> Main["Maintainability"]
    Q --> Use["Usability"]
    Sec --> Sec1["Only allowed users read or change documents"]
    Sec --> Sec2["Only signed-in users call the API"]
    Rel --> Rel1["Deleted documents can be recovered"]
    Rel --> Rel2["Edits are saved without user action"]
    Perf --> Perf1["Document lists are paged"]
    Main --> Main1["Automated tests guard behaviour"]
    Use --> Use1["Save state is visible"]
```

The tree is inferred from the code. The repository does not define a quality model.

## Quality scenarios

| ID | Attribute | Scenario | Source in code | Status |
|----|-----------|----------|----------------|--------|
| QS-01 | Security | A signed-out visitor calls `GET /api/documents` and gets 401. | `requireAuth` in `src/lib/auth-helpers.ts` | Implemented by code reading. Not tested. |
| QS-02 | Security | A signed-in user with no permission reads another user's document and gets 403. | `checkPermission` in `src/app/api/documents/[id]/route.ts` | Implemented by code reading. Not tested. |
| QS-03 | Security | A viewer tries to PATCH a document and gets 403. | `checkPermission(..., "EDITOR")` in `src/app/api/documents/[id]/route.ts` | Implemented by code reading. Not tested. |
| QS-04 | Reliability | When a user row is deleted, that user's owned documents, permissions and comments are deleted too. | `onDelete: Cascade` in `prisma/schema.prisma` | Implemented by schema. Not tested. |
| QS-05 | Reliability | A trashed document can be restored from the trash page. | `src/app/(app)/trash/page.tsx` and `src/app/api/documents/[id]/route.ts` | Not met: the restore request returns 400 (see [R-01](11-risks-and-technical-debt.md)). |
| QS-06 | Performance | A list request asks for 500 documents and gets at most 100 per page. | `Math.min(100, ...)` in `src/app/api/documents/route.ts` | Implemented by code reading. Not measured. |
| QS-07 | Performance | The editor sends a save 2 seconds after the last change. | `setTimeout(..., 2000)` in `src/app/(app)/documents/[id]/page.tsx` | Implemented by code reading. Not measured. |
| QS-08 | Usability | A failed save shows the user an error. | `catch` with no message in `src/app/(app)/documents/[id]/page.tsx` | Not met: failures are silent (see [R-04](11-risks-and-technical-debt.md)). |
| QS-09 | Maintainability | A change to the permission rules is caught by a test. | None | Not met: no automated tests (see [NFR-06](../requirements/traceability-matrix.md)). |

## Performance numbers

Not applicable: no load tests, benchmarks or measured latencies are in the repository.
