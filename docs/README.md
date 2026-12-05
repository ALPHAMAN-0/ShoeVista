# ShoeVista Documentation

This folder documents the ShoeVista code. It is kept in the repo, next to the code it describes.

## What is in each folder
| Path | Holds |
|------|-------|
| [architecture/](architecture/README.md) | Architecture in the arc42 structure: 12 sections, one file each. Start at [architecture/README.md](architecture/README.md). |
| [adr/](adr/README.md) | Architecture decision records, one decision per file, with an index and a blank template. |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix: each requirement, its design, code, tests and status. |

Existing notes outside this folder, at the repo root:
- `ARCHITECTURE.md`: short structure overview and component diagram.
- `CLAUDE.md`: build, run and lint commands for the two packages.
- `README.md`: project summary.

## Docs as code
- Docs live in the repo next to the code. They are Markdown files with Mermaid diagrams.
- A change to the code that changes its structure, behaviour or requirements changes its docs in the same pull request.
- A new architectural decision gets a new ADR. Never rewrite an accepted ADR: mark it superseded and write a new one.
- The requirements traceability matrix gets a row for every new requirement, with its status.
- Paths written in backticks in these docs must exist in the repo.
- Facts that are inferred from code, not stated, are marked `(inferred)`.
