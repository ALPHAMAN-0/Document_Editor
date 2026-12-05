# Document Editor documentation

Last reviewed: 2026-12-05. These docs describe the code as it is in the repository.
Where the root `README.md` describes a feature that the code does not have, these docs say so.

## What is in this folder

| Folder or file | Holds |
|----------------|-------|
| [architecture/](architecture/README.md) | arc42 architecture documentation, one file per section (12 sections) |
| [adr/](adr/README.md) | Architecture Decision Records (ADRs) and the ADR template |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM): requirements, design, code, tests and status |

Other architecture notes that already exist at the repository root:

- `ARCHITECTURE.md` (short directory map and component index)
- `CLAUDE.md` (commands and rules for AI coding agents)

## Docs as code

These rules apply to every change in this repository.

- The docs live in the repository, next to the code. There is no separate wiki.
- The docs are Markdown. Diagrams are Mermaid, so they render on GitHub.
- A change to the code that changes the architecture also changes the docs in the same pull request.
- A new architectural decision gets a new ADR. Never rewrite an accepted ADR. To change a decision, write a new ADR that supersedes the old one, and set the old ADR's status to `superseded`.
- Every new requirement gets a row in the RTM. The row names the design, the code and the test (or says that there is no test).
- Relative links connect the files. Do not paste the same content into two files. Link to it instead.
