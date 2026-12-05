# 3. Context and scope

## Business context

| Partner | Input to the system | Output from the system |
|---------|---------------------|------------------------|
| Signed-in user | Sign-in, document titles and text, trash actions | Documents, editor page, trash list |
| Google OAuth | Identity of the user after consent | Signed-in user profile (name, email, image) |
| GitHub OAuth | Identity of the user after consent | Signed-in user profile (name, email, image) |

## Technical context

| Channel | Protocol | Used for |
|---------|----------|----------|
| Browser to Next.js | HTTPS (assumed in production; `http://localhost:3000` in development) | Pages and JSON API calls under `/api/documents` |
| Next.js to PostgreSQL | Prisma client over the PostgreSQL protocol, via `DATABASE_URL` | All persistent data (`src/lib/prisma.ts`) |
| Next.js to Google and GitHub | OAuth 2.0 redirects and token exchange, run by next-auth | Sign-in (`src/app/api/auth/[...nextauth]/route.ts`) |
| Browser to Next.js (images) | HTTPS | Remote avatar images from `lh3.googleusercontent.com` and `avatars.githubusercontent.com` (`next.config.ts`) |

## Context diagram

```mermaid
flowchart LR
    User["Signed-in user (browser)"]
    App["Document Editor (Next.js app)"]
    DB[("PostgreSQL")]
    Google["Google OAuth"]
    GitHub["GitHub OAuth"]

    User -->|"pages and JSON API"| App
    App -->|"Prisma client"| DB
    App -->|"OAuth sign-in"| Google
    App -->|"OAuth sign-in"| GitHub
```

## Scope

In scope: the Next.js app in `src/`, the Prisma schema in `prisma/schema.prisma`, and the local Docker Compose file.

Out of scope in this repository: the hosting platform, the OAuth app setup in Google and GitHub, and the S3-compatible storage and Redis that the root `README.md` mentions. The code does not use S3 or Redis (see [section 11](11-risks-and-technical-debt.md)).
