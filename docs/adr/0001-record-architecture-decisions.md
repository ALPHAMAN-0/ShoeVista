# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The date above is the date this record was written, not the date of the first decision.

## Context
The repository has a README and two architecture notes at its root (`ARCHITECTURE.md` and `CLAUDE.md`). They describe the structure, but they do not record why the main choices were made or which alternatives were rejected. Choices such as the MERN stack, browser-side cart storage and the layered API are only visible in the code. Future changes need one place to explain these choices.

## Decision
We record architecture decisions as short Markdown files in `docs/adr/`, one decision per file, in the Nygard format. Numbers only go up, and an accepted ADR is superseded, never rewritten.

## Alternatives Considered
### Alternative 1: Keep decisions only in the root notes
- **Pros**: One file to read. The notes already exist.
- **Cons**: No history per decision. No status field. No record of rejected options.
- **Why not**: The root notes describe the current structure. They do not explain trade-offs (inferred).

### Alternative 2: Keep decisions in issues or pull request descriptions
- **Pros**: Written next to the change that made it.
- **Cons**: Hard to find later. Not versioned with the code.
- **Why not**: Not stated in the repo (inferred). ADRs stay in the repository with the code they describe.

## Consequences
### Positive
- New decisions have one home and one format.
- Earlier choices are visible, with their reasons where the code shows them.

### Negative
- Backfilled ADRs are reconstructed from code. Some reasons are marked (inferred).
- Each new decision adds a small writing task.

### Risks
- ADRs drift from the code if they are not updated in the same pull request as the change.
