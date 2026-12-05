# ADR-0004: Use next-auth with OAuth and JWT sessions

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the earliest dated evidence is not in the repository.

## Context
The app must identify the user on each request. The team does not want to store passwords. `src/lib/auth.ts` configures Google and GitHub providers. The login page offers only these two buttons. The `.env.example` file lists the client IDs and secrets for both.

## Decision
We use next-auth (`next-auth` ^4.24.13) with the Google and GitHub OAuth providers, the `@auth/prisma-adapter` adapter, and JWT session strategy. The user id is copied into the token and the session.

## Alternatives Considered
### Alternative 1: Database sessions
- **Pros**: Sessions can be revoked on the server by deleting a row.
- **Cons**: A database read on each request.
- **Why not**: The repository does not say (inferred). The app uses JWT and the `sessions` table is not read by the app code.

### Alternative 2: Email and password login
- **Pros**: No dependency on third-party identity providers.
- **Cons**: Password storage, reset and rate limiting to build and run.
- **Why not**: The repository does not say (inferred). Only OAuth providers are configured.

### Alternative 3: Managed identity service
- **Pros**: Less code to maintain.
- **Cons**: Another external service and another bill.
- **Why not**: The repository does not say (inferred).

## Consequences
### Positive
- No password storage in this app.
- The middleware and the API check the same JWT (`getToken` in `src/middleware.ts`, `getServerSession` in `src/lib/auth-helpers.ts`).

### Negative
- Sign-in works only when the OAuth apps are set up with the right callback URLs. Setup is in the environment variables, not in code.
- Revoking a session takes effect only when the JWT expires. The repository sets no custom expiry.

### Risks
- The root `README.md` and `Auth.md` mention Auth.js v5 and magic links. The code uses next-auth v4 and has no email provider. The docs should be corrected (see [R-11](../architecture/11-risks-and-technical-debt.md)).
