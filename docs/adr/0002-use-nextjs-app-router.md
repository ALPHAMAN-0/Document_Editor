# ADR-0002: Use Next.js App Router

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the earliest dated evidence is not in the repository.

## Context
The app has public pages (login), signed-in pages (dashboard, editor, trash) and JSON endpoints for documents. It needs one project for the pages and the API. `package.json` uses `next` ^16.2.0 and `react` ^19.2.4. The app folder `src/app` uses route groups `(auth)` and `(app)`, and REST handlers in `src/app/api/`.

## Decision
We use Next.js with the App Router in `src/app`, with TypeScript, for both pages and REST route handlers.

## Alternatives Considered
### Alternative 1: Single-page app with a separate API server
- **Pros**: Clear split between client and server. Simple static hosting for the client.
- **Cons**: Two projects to run and deploy. Two sets of build and type config.
- **Why not**: The repository does not say (inferred). The code keeps pages and API in one project.

### Alternative 2: Next.js Pages Router
- **Pros**: Older and widely documented.
- **Cons**: The code uses the App Router folder layout and route groups.
- **Why not**: The repository does not say (inferred).

## Consequences
### Positive
- Pages and API routes share the same TypeScript types and the same `@/` path alias.
- Route groups separate the signed-in layout from the login layout.

### Negative
- Server and client components must be kept apart. Files that use hooks start with `"use client"`, for example `src/app/(app)/dashboard/page.tsx`.

### Risks
- The root `README.md` says "Next.js 14+", and the code uses version 16. The README should name the version in use (see [R-11](../architecture/11-risks-and-technical-debt.md)).
