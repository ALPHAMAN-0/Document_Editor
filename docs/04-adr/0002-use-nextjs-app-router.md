---
status: accepted
date: 2026-03-19
decision-makers: project maintainers
---

# Use Next.js App Router

## Context and Problem Statement

The app has public pages (login), signed-in pages (dashboard, document editor, trash) and JSON
endpoints for documents. It needs one project for the pages and the API. `package.json` pins
`next` ^16.2.0 and `react` ^19.2.4. The routes live in `src/app/`, with route groups `(auth)`
and `(app)`, and the REST handlers live in `src/app/api/`.

## Decision Drivers

* One project serves both the pages and the JSON API.
* Pages and API code share TypeScript types and the `@/` path alias (inferred).
* Signed-in and public pages need different layouts.

## Considered Options

* Next.js with the App Router
* Single-page app with a separate API server
* Next.js Pages Router

## Decision Outcome

Chosen option: "Next.js with the App Router", because pages and REST route handlers share one
TypeScript project, and route groups give the signed-in and public pages their own layouts.

### Consequences

* Good, because pages and route handlers share types and the `@/` path alias.
* Good, because the route groups `(app)` and `(auth)` separate the signed-in layout
  (`src/app/(app)/layout.tsx`) from the login layout (`src/app/(auth)/layout.tsx`).
* Bad, because server and client components must be kept apart. Files that use hooks start with
  `"use client"`, for example `src/app/(app)/dashboard/page.tsx`.

### Confirmation

`next` is listed in `package.json`. Every page is a `page.tsx` under `src/app/`, and every HTTP
endpoint is a `route.ts` under `src/app/api/`.

## Pros and Cons of the Options

### Single-page app with a separate API server

* Good, because client and server are clearly split (inferred).
* Bad, because two projects must be run and deployed, with two build and type configurations
  (inferred).

### Next.js Pages Router

* Good, because it is older and widely documented (inferred).
* Bad, because the code uses the App Router folder layout and route groups.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`package.json`, `src/app/layout.tsx`, `src/app/api/documents/route.ts`,
`src/app/(app)/layout.tsx`, `src/app/(auth)/layout.tsx`. The original reasoning was not recorded;
points marked (inferred) are reconstructed.

The root `README.md` says "Next.js 14+", but the code uses version 16. See
[arc42 §11](../02-arc42/11-risks-and-technical-debt.md), risk R-11.
