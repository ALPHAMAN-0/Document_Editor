# C4 Level 1: System Context, Document Editor

This diagram shows the Document Editor as one box, the end user who uses it, and the two OAuth
providers it relies on for sign-in. It is for everyone.

```mermaid
flowchart TB
    user(["<b>End user</b><br/>[Person]<br/>Signs in, writes, edits and trashes documents"])
    app["<b>Document Editor</b><br/>[Software System]<br/>Lets signed-in users write and keep rich-text documents"]
    google["<b>Google OAuth</b><br/>[External System]<br/>Confirms the user's identity at sign-in"]
    github["<b>GitHub OAuth</b><br/>[External System]<br/>Confirms the user's identity at sign-in"]

    user -->|"Uses in the browser<br/>[HTTPS]"| app
    app -->|"Redirects sign-in to and exchanges codes with<br/>[OAuth 2.0 over HTTPS]"| google
    app -->|"Redirects sign-in to and exchanges codes with<br/>[OAuth 2.0 over HTTPS]"| github

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class user c4person
    class app c4system
    class google,github c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| End user | Person | Web browser | Signs in, then creates, edits, and moves documents to the trash |
| Document Editor | Software System | Next.js 16 | Stores and serves the documents of signed-in users |
| Google OAuth | External System | OAuth 2.0 | Confirms the identity of a user who signs in with Google |
| GitHub OAuth | External System | OAuth 2.0 | Confirms the identity of a user who signs in with GitHub |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| End user | Document Editor | Uses the pages and the document API | HTTPS |
| Document Editor | Google OAuth | Starts sign-in and exchanges the code for a profile | OAuth 2.0 over HTTPS |
| Document Editor | GitHub OAuth | Starts sign-in and exchanges the code for a profile | OAuth 2.0 over HTTPS |

Provider credentials are read from `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GITHUB_CLIENT_ID`
and `GITHUB_CLIENT_SECRET`. Their values are not in the repository.

**Evidence:** `src/lib/auth.ts`, `src/app/(auth)/login/page.tsx`, `src/app/api/auth/[...nextauth]/route.ts`,
`next.config.ts`, `.env.example`
