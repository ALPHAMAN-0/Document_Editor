# C4 model

The [C4 model](https://c4model.com) shows the architecture as maps at different zoom levels,
from the whole system down to the code. Each level answers a different question, and each page
here is one level.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System Context](01-system-context.md) | The system as one box, its user and the external systems it talks to | Everyone |
| 2 | [Container](02-container.md) | The runnable parts (Web App, Database) and how they talk | Technical people |
| 3 | [Component](03-component.md) | The main parts inside the Web App | Developers |
| 4 | [Code](04-code.md) | The core domain model (database entities) | Developers |
| + | [Deployment](05-deployment.md) | Where the containers run locally, and what is unknown | Developers, operators |

Names are the same on every page and in [arc42](../02-arc42/README.md) and the
[ADRs](../04-adr/README.md). The names used are: End user, Document Editor, Web App, Database,
Google OAuth, GitHub OAuth, and the Web App components Pages, Middleware, Auth Config, Document
API, Permission Helpers, Prisma Client, Editor, Save State Store and Layout UI.

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and
   components) and a one-line responsibility.
2. Every arrow has one direction and a label: what it does, plus the protocol or technology.
3. Every diagram has a heading that says its level and scope.
4. A diagram has at most about 15 to 20 elements. Larger areas are split.
5. Names are the same everywhere: in all levels, in arc42, in the ADRs and in the RTM.
6. Only what exists. Every element and arrow is backed by code or configuration. Platform
   behaviour that the code does not call directly is not drawn.
