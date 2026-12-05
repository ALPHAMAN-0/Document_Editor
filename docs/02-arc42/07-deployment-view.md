# 7. Deployment view

This section describes how the system runs. The repository has no production hosting file, so the
view covers the local setup only.

## Infrastructure

The [C4 deployment diagram](../03-c4-model/05-deployment.md) shows the local setup: a Next.js
process on the developer machine, and a PostgreSQL container started by Docker Compose.

Production hosting is not known. The repository has no Dockerfile, no CI workflow folder, no
`vercel.json`, no `netlify.toml`, no `Procfile` and no Kubernetes manifest.

## Environments

| Environment | How it is reached |
|-------------|-------------------|
| Local development | `npm run dev` on `http://localhost:3000`; PostgreSQL on port 5432 from Docker Compose |
| Production | Unknown: not defined in the repository |

## Build and run

| Step | Command (from `package.json`) | Notes |
|------|-------------------------------|-------|
| Install | `npm install` | Uses `package-lock.json` |
| Start the database | `docker compose up -d` | Starts `postgres` (postgres:15-alpine) and `redis` (redis:7-alpine). The code uses only PostgreSQL. |
| Apply the schema | `npm run db:push` or `npm run db:migrate` | `prisma/` has no `migrations/` folder, so `db:migrate` creates the first one |
| Seed data | `npm run db:seed` | The script runs `tsx prisma/seed.ts`, but that file is not in the repository (see [risk R-12](11-risks-and-technical-debt.md)) |
| Development server | `npm run dev` | Runs `next dev` |
| Production build | `npm run build` | Runs `next build` |
| Production server | `npm run start` | Runs `next start` |
| Lint | `npm run lint` | Runs `next lint` |

## Configuration

Names only. Values are set in a local env file (not in version control) or in the host's
environment. The names come from `.env.example` and from the code that reads them.

| Environment variable | Purpose | Required |
|----------------------|---------|----------|
| `DATABASE_URL` | PostgreSQL connection, read by `prisma/schema.prisma` | Yes |
| `NEXTAUTH_URL` | Base URL of the app, used by next-auth (`.env.example`) | Yes for production |
| `NEXTAUTH_SECRET` | Secret that next-auth uses to sign the session token | Yes |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Google sign-in, read by `src/lib/auth.ts` | Needed for Google sign-in |
| `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET` | GitHub sign-in, read by `src/lib/auth.ts` | Needed for GitHub sign-in (`.env.example` marks it optional) |

The root `README.md` also names `REDIS_URL`, `S3_ENDPOINT`, `S3_ACCESS_KEY`, `S3_SECRET_KEY`,
`S3_BUCKET` and `HOCUSPOCUS_SECRET`. The code does not read them.

## Remote images

`next.config.ts` allows remote images from `lh3.googleusercontent.com` and
`avatars.githubusercontent.com`. This list is for the avatars from the OAuth providers.

**Evidence:** `docker-compose.yml`, `package.json`, `.env.example`, `prisma/schema.prisma`,
`src/lib/auth.ts`, `next.config.ts`, `README.md`
