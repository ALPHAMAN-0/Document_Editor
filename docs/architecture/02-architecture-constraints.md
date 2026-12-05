# 2. Architecture constraints

## Technical constraints

| Constraint | Source |
|------------|--------|
| Next.js 16 App Router with TypeScript | `package.json` (`next` ^16.2.0, `typescript` ^5.9.3) |
| React 19 | `package.json` (`react` ^19.2.4) |
| PostgreSQL with Prisma ORM. The provider is set to `postgresql`. | `prisma/schema.prisma` |
| Node.js 18 or later (stated in the prerequisites) | `README.md` |
| Docker and Docker Compose for the local database | `README.md`, `docker-compose.yml` |
| Authentication only through Google or GitHub OAuth. No email or password login is in the code. | `src/lib/auth.ts`, `src/app/(auth)/login/page.tsx` |
| Environment variables for the database, auth secret, and OAuth client IDs and secrets | `.env.example`, `src/lib/auth.ts` |
| Tailwind CSS v4 with CSS variables for theme colours | `package.json` (`tailwindcss` ^4.2.2), `src/app/globals.css` |

## Organisational constraints

Not applicable: no team, process or hosting constraints are written in the repository. The package author field in `package.json` is the only ownership information.

## Conventions

| Convention | Evidence |
|------------|----------|
| npm is the package manager. `package-lock.json` is the lock file. | `package-lock.json`, `CLAUDE.md` |
| The Prisma schema is the source of truth for the database. | `CLAUDE.md`, `prisma/schema.prisma` |
| Route groups `(auth)` and `(app)` split public and signed-in pages. | `src/app/(auth)/layout.tsx`, `src/app/(app)/layout.tsx` |
| The `@/` path alias points to `src/`. | Imports across `src/` |
| API errors use JSON bodies with an `error` field. | `src/app/api/documents/route.ts` |

## Known constraint mismatches

- The root `README.md` names Tiptap v2 and Auth.js v5. The code uses Tiptap 3 (`@tiptap/*` ^3.20.4) and next-auth v4 (`next-auth` ^4.24.13). See [risk R-11](11-risks-and-technical-debt.md).
