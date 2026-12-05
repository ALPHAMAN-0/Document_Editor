# C4 Deployment: local development

This supplementary diagram shows where the containers run when the project is set up locally,
from the files in the repository. The repository has no production hosting file, so production
hosting is unknown. It is for developers and operators.

```mermaid
flowchart TB
    subgraph devMachine ["Developer machine [Deployment node: local Node.js process]"]
        webI["<b>Web App</b><br/>[Container: Next.js 16 dev or start server]<br/>Serves on port 3000"]
    end
    subgraph compose ["Docker Compose [Deployment node: local containers]"]
        dbI[("<b>Database</b><br/>[Container: postgres:15-alpine]<br/>Port 5432, database document_editor")]
    end

    webI -->|"Connects with DATABASE_URL<br/>[PostgreSQL protocol]"| dbI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class webI,dbI c4container
    style devMachine fill:none,stroke:#444444
    style compose fill:none,stroke:#444444
```

## Notes

* The Web App runs with `npm run dev` (`next dev`) or with `npm run build` and `npm run start`.
* `docker-compose.yml` also starts Redis 7, but no code reads it.
* No Dockerfile, CI workflow, `vercel.json` or other hosting file exists in the repository.
  Production hosting, and whether the app runs as a container there, is unknown.
* The OAuth providers are reached over the internet. Their setup is outside the repository.

**Evidence:** `docker-compose.yml`, `package.json` (scripts), `.env.example`, `README.md` (Installation)
