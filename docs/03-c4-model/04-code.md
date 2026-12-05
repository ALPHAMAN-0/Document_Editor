# C4 Level 4: Code, core domain model

This diagram shows the database entities in `prisma/schema.prisma` that the app uses. Only the
fields and relations the schema defines are shown. Some fields are left out, for example the
Auth.js tables `accounts`, `sessions` and `verification_tokens`. It is for developers.

```mermaid
classDiagram
    class User {
        +String id
        +String name
        +String email
        +String image
    }
    class Document {
        +String id
        +String title
        +String ownerId
        +String contentHtml
        +Int wordCount
        +DateTime deletedAt
    }
    class DocumentPermission {
        +String id
        +String documentId
        +String userId
        +PermissionRole role
    }
    class DocumentVersion {
        +String id
        +String documentId
        +String title
        +String label
    }
    class Comment {
        +String id
        +String documentId
        +String authorId
        +String content
        +Boolean resolved
        +Boolean isSuggestion
    }
    class PermissionRole {
        <<enumeration>>
        VIEWER
        COMMENTER
        EDITOR
        ADMIN
    }
    User "1" --> "*" Document : owns
    Document "1" *-- "*" DocumentPermission : grants
    User "1" --> "*" DocumentPermission : holds
    Document "1" *-- "*" DocumentVersion : keeps
    Document "1" *-- "*" Comment : has
    User "1" --> "*" Comment : writes
    DocumentPermission --> PermissionRole : has role
```

## Notes

* `DocumentVersion` and `Comment` exist in the schema, but no route or page reads or writes them.
  Version history and comments are not implemented (see [RTM](../05-rtm/README.md) FR-15 and FR-16).
* Deleting a user, or a document, cascades to the rows that depend on it (`onDelete: Cascade`).
* `Document.deletedAt` marks a soft-deleted document. The document list filters on it.
* `Document.content` also exists in the schema. The app writes an empty string on create and never
  updates it. The HTML body is in `contentHtml`.

**Evidence:** `prisma/schema.prisma`, `src/app/api/documents/route.ts`, `src/lib/auth-helpers.ts`
