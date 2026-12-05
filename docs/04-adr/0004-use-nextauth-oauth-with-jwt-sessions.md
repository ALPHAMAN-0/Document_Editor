---
status: accepted
date: 2026-03-19
decision-makers: project maintainers
---

# Use next-auth with OAuth and JWT sessions

## Context and Problem Statement

The app must identify the user on each request, and the team does not want to store passwords.
`src/lib/auth.ts` configures Google and GitHub as OAuth providers, and the login page offers only
these two buttons. How should users sign in, and where should the session live?

## Decision Drivers

* No password storage in this app.
* Sign-in must work in both the middleware and the API routes.
* Little code to maintain.

## Considered Options

* next-auth v4 with Google and GitHub OAuth, the Prisma adapter and JWT sessions
* Database sessions
* Email and password login
* A managed identity service

## Decision Outcome

Chosen option: "next-auth v4 with Google and GitHub OAuth, the Prisma adapter and JWT sessions",
because the OAuth flow is handled by a library, no password is stored, and the JWT can be checked
both in the middleware and in the API routes without a database read.

### Consequences

* Good, because no password is stored in this app.
* Good, because the middleware (`src/middleware.ts`) and the API helpers
  (`src/lib/auth-helpers.ts`) read the same token, through `getToken` and `getServerSession`.
* Bad, because sign-in works only when each OAuth app is set up with the right callback URL. That
  setup is in the provider consoles and the environment variables, not in the code.
* Bad, because a signed-in session can only be ended by its JWT expiry. The repository sets no
  custom expiry (inferred: the default applies).

### Confirmation

`src/lib/auth.ts` sets `session.strategy` to `"jwt"`, and the JWT callback copies `user.id` into
the token. The type for the session is declared in `src/types/next-auth.d.ts`. A review should
fail any change that adds password fields to `prisma/schema.prisma`.

## Pros and Cons of the Options

### Database sessions

* Good, because a session can be revoked on the server by deleting its row (inferred).
* Bad, because each request needs a database read (inferred).

### Email and password login

* Good, because it does not depend on third-party identity providers (inferred).
* Bad, because password storage, reset and rate limiting must be built and run (inferred).

### A managed identity service

* Good, because less code is maintained in the app (inferred).
* Bad, because it is another external service with its own cost (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`src/lib/auth.ts`, `src/middleware.ts`, `src/app/(auth)/login/page.tsx`,
`src/app/api/auth/[...nextauth]/route.ts`, `src/types/next-auth.d.ts`, `.env.example`,
`package.json` (`next-auth` ^4.24.13, `@auth/prisma-adapter` ^2.11.1). The original reasoning was
not recorded; points marked (inferred) are reconstructed.

The root `README.md` names Auth.js v5, but the code uses next-auth v4 and has no email provider.
See [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), risk R-11.
