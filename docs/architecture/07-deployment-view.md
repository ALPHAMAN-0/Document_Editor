# 7. Deployment view

## Build and run

| Step | Command (from `package.json`) | Notes |
|------|-------------------------------|-------|
| Install | `npm install` | Uses `package-lock.json` |
| Start the database | `docker compose up -d` | Starts `postgres` (postgres:15-alpine) and `redis` (redis:7-alpine) from `docker-compose.yml` |
| Apply the schema | `npm run db:push` or `npm run db:migrate` | `prisma/` has no `migrations/` folder yet, so `db:migrate` will create the first one |
| Seed data | `npm run db:seed` | The script runs tsx on prisma/seed.ts, but that file is not in the repository (see [risk R-12](11-risks-and-technical-debt.md)) |
| Development server | `npm run dev` | Runs `next dev` |
| Production build | `npm run build` | Runs `next build` |
| Production server | `npm run start` | Runs `next start` |

## Runtime topology

```mermaid
flowchart LR
    Browser["Browser"]
    Next["Next.js server (npm run start)"]
    PG[("PostgreSQL 15 (docker compose)")]
    Redis["Redis 7 (docker compose, not used by code)"]
    OAuth["Google and GitHub OAuth"]

    Browser -->|"HTTP on port 3000"| Next
    Next -->|"DATABASE_URL"| PG
    Next -->|"OAuth"| OAuth
    Redis -. "running but unused" .- Next
```

## Environment variables

Names only. Values are set in a local env file (not in version control) or in the host's environment. Do not commit real values.

| Name | Used by | Required |
|------|---------|----------|
| `DATABASE_URL` | `prisma/schema.prisma` | Yes |
| `NEXTAUTH_URL` | next-auth (set in `.env.example`) | Yes for production |
| `NEXTAUTH_SECRET` | next-auth (read from the environment by next-auth) | Yes |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | `src/lib/auth.ts` | Needed for Google sign-in |
| `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET` | `src/lib/auth.ts` | Needed for GitHub sign-in (`.env.example` marks it optional) |

The root `README.md` also names `REDIS_URL`, `S3_ENDPOINT`, `S3_ACCESS_KEY`, `S3_SECRET_KEY`, `S3_BUCKET` and `HOCUSPOCUS_SECRET`. The code does not read them.

## Not in the repository

Not applicable: no Dockerfile, CI workflow folder, vercel.json or hosting config is in the repository. The deployment target is not known from the code.

## Remote images

`next.config.ts` allows remote images from `lh3.googleusercontent.com` and `avatars.githubusercontent.com`. This list is needed for avatars from the OAuth providers.
