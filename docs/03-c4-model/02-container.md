# C4 Level 2: Container, Document Editor

This diagram zooms into the Document Editor. It shows its two containers, the Web App and the
Database, and the external OAuth providers. It is for technical people.

```mermaid
flowchart TB
    user(["<b>End user</b><br/>[Person]<br/>Uses the editor in a browser"])
    subgraph boundary ["Document Editor [Software System]"]
        web["<b>Web App</b><br/>[Container: Next.js 16, React 19, TypeScript]<br/>Serves the pages, runs the middleware and the REST route handlers"]
        db[("<b>Database</b><br/>[Container: PostgreSQL 15]<br/>Users, documents, permissions and comments")]
    end
    google["<b>Google OAuth</b><br/>[External System]<br/>Identity provider for sign-in"]
    github["<b>GitHub OAuth</b><br/>[External System]<br/>Identity provider for sign-in"]

    user -->|"Opens pages and calls the document API using<br/>[HTTPS]"| web
    web -->|"Reads and writes data using<br/>[SQL through Prisma, DATABASE_URL]"| db
    web -->|"Signs users in using<br/>[OAuth 2.0 over HTTPS]"| google
    web -->|"Signs users in using<br/>[OAuth 2.0 over HTTPS]"| github

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class user c4person
    class web,db c4container
    class google,github c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

Redis runs in `docker-compose.yml`, but no code reads it, so it is not drawn.

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| End user | Person | Web browser | Uses the pages and the editor |
| Web App | Container | Next.js 16 (App Router), React 19, TypeScript | Serves the pages, checks sign-in in the middleware, and serves the REST route handlers under `/api` |
| Database | Container (data store) | PostgreSQL 15, Prisma 6 client | Stores users, sessions, documents, document versions, permissions and comments |
| Google OAuth | External System | OAuth 2.0 | Identity provider for Google sign-in |
| GitHub OAuth | External System | OAuth 2.0 | Identity provider for GitHub sign-in |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| End user | Web App | Opens pages and calls `/api/documents` | HTTPS |
| Web App | Database | Reads and writes all persistent data | SQL through Prisma, `DATABASE_URL` |
| Web App | Google OAuth | Signs users in | OAuth 2.0 over HTTPS |
| Web App | GitHub OAuth | Signs users in | OAuth 2.0 over HTTPS |

The Web App is one Next.js project. Its browser code (the editor and the layout) and its server
code (the route handlers) are in the same deployable unit. Level 3 shows the parts.

**Evidence:** `package.json`, `prisma/schema.prisma`, `docker-compose.yml`, `src/lib/prisma.ts`,
`src/lib/auth.ts`, `src/app/api/documents/route.ts`
