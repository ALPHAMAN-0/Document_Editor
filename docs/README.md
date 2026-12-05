# Document Editor: documentation

Document Editor is a Next.js 16 web app for writing rich-text documents. Signed-in users sign in
with Google or GitHub, then create, edit and move their documents to a trash list. The data is
stored in PostgreSQL through Prisma.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are… | Read |
|----------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files are outside `docs/` and were not written by this documentation set. They were not
changed by it. Some describe planned features that the code does not have (see
[arc42 §11](02-arc42/11-risks-and-technical-debt.md), risk R-10).

- [README.md](../README.md): the project readme, with setup steps and a feature list.
- [ARCHITECTURE.md](../ARCHITECTURE.md): a short directory map and component index.
- [plan.md](../plan.md): the original plan, including the planned real-time design.
- [CLAUDE.md](../CLAUDE.md): commands and rules for AI coding agents.
- [Instruction.md](../Instruction.md): setup instructions for generating project notes.
- Topic notes at the root: [Auth.md](../Auth.md), [Database.md](../Database.md),
  [API_Routes.md](../API_Routes.md), [App_Router.md](../App_Router.md),
  [Prisma_Client.md](../Prisma_Client.md), [Editor_Store.md](../Editor_Store.md),
  [Editor_UI.md](../Editor_UI.md), [Layout_UI.md](../Layout_UI.md). Not checked line by line in this update.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `93b5afd` | Whole repository: migrated from the 2026-12-05 layout (arc42, ADRs and RTM) to the five pillars |
