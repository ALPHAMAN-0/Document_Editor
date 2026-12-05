# 1. Introduction and goals

This section says what the system does, the quality goals that the code points to, and who uses it.

## Requirements overview

Document Editor is a web app for writing rich-text documents. A user signs in, creates a document,
edits its title and body, and moves it to a trash list. The package description in `package.json`
calls it a "Google Docs-style collaborative document editor". The code today is a single-user
editor with autosave. [Section 11](11-risks-and-technical-debt.md) lists the gap between the
description and the code. The full list of requirements is in the [RTM](../05-rtm/README.md).

Key features in the code:

- Sign in with Google or GitHub OAuth (FR-01, [RTM](../05-rtm/README.md#functional-requirements)).
- Create a document, list documents, and open one by id (FR-04, FR-05, FR-06).
- Rich-text editing: headings, lists, tables, task lists, block quotes, code blocks with syntax
  highlighting, links (typed or pasted, autolinked), highlight, text colour, text alignment and
  images from a URL (FR-08).
- Autosave: the body is saved 2 seconds after the last change, and the title is saved when the
  title field loses focus (FR-07, FR-21).
- Soft delete to a trash list, with a page that lists trashed documents (FR-11, FR-13).
- Role checks for the viewer, commenter, editor and admin roles, plus the owner (FR-09).

Features in the root `README.md` that the code does not have: real-time collaboration, a sharing
dialog and invitations, comments and suggestions, version history, PDF and DOCX export, offline
editing, and image upload to S3-compatible storage. Each is listed as `Not implemented` in the
[RTM](../05-rtm/README.md).

## Quality goals

The repository does not state quality goals. The goals below are inferred from the code, and each
motivation is marked `(inferred)`.

| Priority | Goal (ISO 25010) | Motivation | Requirement |
|----------|------------------|------------|-------------|
| 1 | Security: only allowed users can read or change a document | Every document route calls `checkPermission` or the owner check (`src/lib/auth-helpers.ts`) (inferred) | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 2 | Reliability: edits are not lost | Autosave writes the body to the database (`src/app/(app)/documents/[id]/page.tsx`) (inferred). Save failures are silent, so this goal is only partly met. | NFR-07 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 3 | Reliability: deleted documents can be recovered | Delete sets `deletedAt` instead of removing the row (`src/app/api/documents/[id]/route.ts`) (inferred). Restore is broken today. | FR-12 ([RTM](../05-rtm/README.md#functional-requirements)) |
| 4 | Usability: local setup is easy | One Docker Compose file starts the database (`docker-compose.yml`) (inferred) | NFR-08 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

## Stakeholders

| Role | Interest |
|------|----------|
| End user (document owner or collaborator) | Create, edit and find documents (inferred) |
| Maintainer | Change the code and keep these docs correct (inferred) |
| Operator (self-hoster) | Run the app with PostgreSQL and OAuth apps (inferred from `.env.example`) |

**Evidence:** `package.json`, `README.md`, `src/lib/auth-helpers.ts`, `src/app/(app)/documents/[id]/page.tsx`,
`src/app/api/documents/[id]/route.ts`, `docker-compose.yml`, `.env.example`
