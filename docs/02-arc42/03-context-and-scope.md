# 3. Context and scope

This section says who and what the system talks to, from the outside.

## Business context

| Partner | What it sends to the system | What it gets back |
|---------|-----------------------------|-------------------|
| End user | Sign-in, document titles and text, trash actions | Documents, the editor page, the trash list |
| Google OAuth | Identity of the user after consent | Signed-in user profile (name, email, image), stored in the `users` table |
| GitHub OAuth | Identity of the user after consent | Signed-in user profile (name, email, image), stored in the `users` table |

## Technical context

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Browser to Web App | HTTPS in production (inferred); `http://localhost:3000` in development (`NEXTAUTH_URL` in `.env.example`) | Pages and the JSON API under `/api/documents` |
| Web App to PostgreSQL | SQL over TCP through the Prisma client, using `DATABASE_URL` | All persistent data (`src/lib/prisma.ts`) |
| Web App to Google and GitHub | OAuth 2.0 redirects and token exchange, run by next-auth | Sign-in (`src/app/api/auth/[...nextauth]/route.ts`) |
| Browser to avatar hosts | HTTPS | Remote avatar images from `lh3.googleusercontent.com` and `avatars.githubusercontent.com` (`next.config.ts`) |

## Diagram

The context diagram is at [C4 Level 1: System Context](../03-c4-model/01-system-context.md).

## Scope

In scope: the Next.js app in `src/`, the Prisma schema in `prisma/schema.prisma`, and the local
Docker Compose file.

Out of scope in this repository: the hosting platform, the OAuth app setup in Google and GitHub,
and the S3-compatible storage and Redis that the root `README.md` mentions. The code does not use
S3, and it does not use Redis (see [section 11](11-risks-and-technical-debt.md)).

**Evidence:** `src/lib/prisma.ts`, `src/lib/auth.ts`, `src/app/api/auth/[...nextauth]/route.ts`,
`next.config.ts`, `docker-compose.yml`, `src/components/editor/Editor.tsx`
