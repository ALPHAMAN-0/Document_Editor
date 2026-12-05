# 2. Architecture (arc42)

This folder follows the [arc42](https://arc42.org) template. Each section is one file.

Document Editor is a Next.js 16 web application (App Router, TypeScript, React 19). Signed-in
users create, edit and soft-delete rich-text documents. They sign in with Google or GitHub OAuth.
Data is stored in PostgreSQL through Prisma. The database has role-based permission rows, but the
app has no way to grant a role yet, so there is no sharing. Real-time collaboration, version
history, comments and export are described in the root `README.md` and `plan.md`, but the code
for them is not in the repository.

## Sections

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | A single-user rich-text editor with autosave, soft delete and OAuth sign-in |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Next.js 16, React 19, PostgreSQL with Prisma, OAuth-only sign-in |
| 3 | [Context and scope](03-context-and-scope.md) | Users, Google and GitHub OAuth, PostgreSQL; hosting is out of scope |
| 4 | [Solution strategy](04-solution-strategy.md) | Pages and API in one Next.js project; HTML body with autosave; JWT sessions |
| 5 | [Building block view](05-building-block-view.md) | Pages, route handlers, editor, layout, auth helpers, Prisma client |
| 6 | [Runtime view](06-runtime-view.md) | Sign-in, create and open, autosave, and the trash flow as it works today |
| 7 | [Deployment view](07-deployment-view.md) | Local setup with Docker Compose and npm scripts; no hosting file in the repository |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Authentication, route protection, authorization, validation, errors, persistence |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Links to the seven ADRs |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and scenarios with their current status |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Restore broken, no tests, silent save failures, env file rules |
| 12 | [Glossary](12-glossary.md) | Terms used in the code and in these docs |

## Quick tour

For a ten-minute overview, read [§1](01-introduction-and-goals.md), [§3](03-context-and-scope.md),
[§4](04-solution-strategy.md) and [§5](05-building-block-view.md). The diagrams are in
[C4 model](../03-c4-model/README.md). The decisions are in the [ADR index](../04-adr/README.md).
The requirements are in the [RTM](../05-rtm/README.md).

**Evidence:** `README.md`, `plan.md`, `package.json`, `src/app/`
