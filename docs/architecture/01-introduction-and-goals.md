# 1. Introduction and goals

## Purpose

Document Editor is a web app for writing rich-text documents. A user signs in, creates a document, edits its title and body, and moves it to a trash list. The package description in `package.json` calls it a "Google Docs-style collaborative document editor". The code today is a single-user editor with autosave. See [section 11](11-risks-and-technical-debt.md) for the gap between the description and the code.

## Key features in the code

- Sign in with Google or GitHub OAuth (`src/lib/auth.ts`, `src/app/(auth)/login/page.tsx`).
- Create a document, list documents, and open one by id (`src/app/api/documents/route.ts`, `src/app/api/documents/[id]/route.ts`).
- Rich-text editing with a formatting toolbar: headings, lists, tables, task lists, links, highlight, text colour, code blocks with syntax highlighting, and text alignment (`src/components/editor/extensions/index.ts`, `src/components/editor/EditorToolbar.tsx`).
- Autosave: the body is saved 2 seconds after the last change, and the title is saved on blur (`src/app/(app)/documents/[id]/page.tsx`).
- Soft delete to a trash list, with a page that lists trashed documents (`src/app/(app)/trash/page.tsx`).
- Role checks for viewer, commenter, editor and admin roles, plus the owner (`src/lib/auth-helpers.ts`).

## Key features in the root README but not in the code

Real-time collaboration, sharing dialog and invitations, comments and suggestions, version history, PDF and DOCX export, offline editing, and image upload to S3-compatible storage. Each is listed as `Not implemented` in the [traceability matrix](../requirements/traceability-matrix.md).

## Quality goals (inferred from the code)

The repository does not state quality goals. These goals are inferred from the code. Each one is marked `(inferred)`.

| Priority | Goal | Why (inferred) |
|----------|------|----------------|
| 1 | Only allowed users can read or change a document | Every document route calls `checkPermission` (`src/lib/auth-helpers.ts`) |
| 2 | Edits are not lost | Autosave writes the body to the database (`src/app/(app)/documents/[id]/page.tsx`) |
| 3 | Deleted documents can be recovered | Delete sets `deletedAt` instead of removing the row (`src/app/api/documents/[id]/route.ts`) |
| 4 | Easy local setup | One Docker Compose file starts the database (`docker-compose.yml`) |

## Stakeholders

| Role | Interest |
|------|----------|
| Document owners and editors (end users) | Create, edit and find documents (inferred) |
| Developers in this repository | Change the code and keep these docs correct (inferred) |
| Self-hosters or operators | Run the app with PostgreSQL and OAuth apps (inferred from `.env.example`) |
