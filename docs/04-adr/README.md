# Architecture Decision Records

This folder records the significant technical decisions of Document Editor in the
[MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-03-19 |
| [0002](0002-use-nextjs-app-router.md) | Use Next.js App Router | accepted | 2026-03-19 |
| [0003](0003-use-postgresql-with-prisma.md) | Use PostgreSQL with Prisma | accepted | 2026-03-19 |
| [0004](0004-use-nextauth-oauth-with-jwt-sessions.md) | Use next-auth with OAuth and JWT sessions | accepted | 2026-03-19 |
| [0005](0005-store-editor-content-as-html-with-autosave.md) | Store editor content as HTML with autosave | accepted | 2026-03-19 |
| [0006](0006-role-based-document-permissions.md) | Use role-based document permissions | accepted | 2026-03-19 |
| [0007](0007-use-tiptap-for-rich-text-editing.md) | Use Tiptap for rich-text editing | accepted | 2026-03-19 |

ADR-0002 to ADR-0007 were written from the code. Each file says so in its More Information
section. The dates are the earliest git evidence, and the reasoning behind each decision is not
recorded in the repository.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`, and add it to the same commit (or pull request) as the
   code change.
3. Set `status: accepted` when the change is on `main`, and add a row to this table and to
   [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to
   `superseded by ADR-NNNN`. Do not edit the old ADR's content.
