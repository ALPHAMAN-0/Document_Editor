# 10. Quality requirements

This section lists the quality attributes that the code shows, with the status of each one. The
repository does not define a quality model, so the tree and the scenarios are inferred from the
code.

## Quality tree

```mermaid
flowchart LR
    Q["Quality"]
    Q --> Sec["Security"]
    Q --> Rel["Reliability"]
    Q --> Perf["Performance efficiency"]
    Q --> Main["Maintainability"]
    Q --> Use["Usability"]
    Sec --> QS01["QS-01, QS-02, QS-03"]
    Rel --> QS04["QS-04, QS-05"]
    Perf --> QS06["QS-06, QS-07"]
    Main --> QS09["QS-09"]
    Use --> QS08["QS-08"]
```

## Quality scenarios

Each scenario is written as source, stimulus and response. The measure is `Target not defined`
unless the code states one.

| ID | Attribute | Scenario | Measure | Related requirement | Status |
|----|-----------|----------|---------|---------------------|--------|
| QS-01 | Security | A signed-out visitor calls `GET /api/documents` and gets 401 (`requireAuth`, `src/lib/auth-helpers.ts`) | Target not defined | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Implemented by code reading. Not tested. |
| QS-02 | Security | A signed-in user with no permission reads another user's document and gets 403 (`src/app/api/documents/[id]/route.ts`) | Target not defined | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Implemented by code reading. Not tested. |
| QS-03 | Security | A viewer tries to PATCH a document and gets 403 (`checkPermission(..., "EDITOR")`) | Target not defined | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Implemented by code reading. Not tested. |
| QS-04 | Reliability | When a user row is deleted, the user's owned documents, permissions and comments are deleted too (`onDelete: Cascade`, `prisma/schema.prisma`) | Target not defined | NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Implemented by schema. Not tested. |
| QS-05 | Reliability | A trashed document can be restored from the trash page | Target not defined | FR-12 ([RTM](../05-rtm/README.md#functional-requirements)) | Not met: the restore request returns 400 (see [R-01](11-risks-and-technical-debt.md)). |
| QS-06 | Performance efficiency | A list request asks for 500 documents and gets at most 100 per page (`Math.min(100, ...)`) | Maximum 100 per page | NFR-05 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Implemented by code reading. Not measured. |
| QS-07 | Performance efficiency | The editor sends a save 2 seconds after the last change (`setTimeout(..., 2000)`) | 2 seconds | NFR-07 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Implemented by code reading. Not measured. |
| QS-08 | Usability | A failed save shows the user an error | Target not defined | NFR-07 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Not met: failures are silent (see [R-04](11-risks-and-technical-debt.md)). |
| QS-09 | Maintainability | A change to the permission rules is caught by a test | Target not defined | NFR-06 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Not met: there are no automated tests. |

## Performance numbers

Not applicable: no load tests, benchmarks or measured latencies are in the repository.

**Evidence:** `src/lib/auth-helpers.ts`, `src/app/api/documents/route.ts`,
`src/app/api/documents/[id]/route.ts`, `src/app/(app)/documents/[id]/page.tsx`, `prisma/schema.prisma`
