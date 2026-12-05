# Architecture (arc42)

This folder follows the [arc42](https://arc42.org) template. Each section is one file.

Document Editor is a Next.js 16 web application (App Router, TypeScript, React 19). It lets signed-in users create, edit and soft-delete rich-text documents. Users sign in with Google or GitHub OAuth. Data is stored in PostgreSQL through Prisma. The app has role-based document permissions in the database, but the code does not yet have a sharing feature. Real-time collaboration, version history, comments and export are described in the root `README.md` and `plan.md`, but the code for them is not in the repository.

## Sections

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

Decisions are in the [ADR folder](../adr/README.md). Requirements are in the [traceability matrix](../requirements/traceability-matrix.md).
