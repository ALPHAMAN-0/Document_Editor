# 2. Architecture constraints

This section lists the limits that the architecture must respect.

## Technical constraints

| Constraint | Background / evidence |
|------------|------------------------|
| Next.js 16 App Router with TypeScript (`next` ^16.2.0, `typescript` ^5.9.3) | `package.json`, `src/app/` |
| React 19 (`react` ^19.2.4) | `package.json` |
| PostgreSQL with the Prisma ORM (`@prisma/client` ^6.19.2); the provider is `postgresql` | `prisma/schema.prisma`, `docker-compose.yml` (`postgres:15-alpine`) |
| Node.js 18 or later for local development (stated in the prerequisites) | `README.md` |
| Docker and Docker Compose for the local database | `README.md`, `docker-compose.yml` |
| Sign-in only through Google or GitHub OAuth. No email or password login exists in the code. | `src/lib/auth.ts`, `src/app/(auth)/login/page.tsx` |
| Configuration from environment variables: database URL, auth secret and URL, OAuth client IDs and secrets | `.env.example`, `src/lib/auth.ts`, `prisma/schema.prisma` |
| Tailwind CSS v4 with CSS variables for theme colours (`tailwindcss` ^4.2.2) | `package.json`, `src/app/globals.css` |
| Rich text through Tiptap 3 (`@tiptap/react` ^3.20.4) | `package.json`, `src/components/editor/` |

## Organisational constraints

Not applicable: no team, process or hosting constraint is written in the repository. The `author`
field in `package.json` is the only ownership information, and the licence is ISC in `package.json`.

## Conventions

| Convention | Evidence |
|------------|----------|
| npm is the package manager. `package-lock.json` is the lock file. | `package-lock.json`, `CLAUDE.md` |
| The Prisma schema is the source of truth for the database. Changes are applied with `npm run db:push` or `npm run db:migrate`. | `CLAUDE.md`, `prisma/schema.prisma`, `package.json` |
| Route groups `(auth)` and `(app)` split the public and the signed-in pages. | `src/app/(auth)/layout.tsx`, `src/app/(app)/layout.tsx` |
| Imports use the `@/` alias for `src/`. | `src/app/api/documents/route.ts`, `src/lib/auth.ts` |
| Client components start with `"use client"`. | `src/app/(app)/documents/[id]/page.tsx`, `src/components/editor/Editor.tsx` |
| API errors use JSON bodies with an `error` field. | `src/app/api/documents/route.ts` |

## Known constraint mismatches

- The root `README.md` names Tiptap v2 and Auth.js v5. The code uses Tiptap 3 and next-auth v4.
  See [risk R-11](11-risks-and-technical-debt.md).
- The root `README.md` says `npm run test`, `npm run test:e2e` and `npm run collab` exist. They are
  not in `package.json`. See [risk R-12](11-risks-and-technical-debt.md).

**Evidence:** `package.json`, `prisma/schema.prisma`, `src/lib/auth.ts`, `README.md`, `CLAUDE.md`
