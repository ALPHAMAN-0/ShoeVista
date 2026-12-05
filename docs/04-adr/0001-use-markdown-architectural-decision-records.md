---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were not written down, so the reasons behind the current
design are hard to recover. The root notes `ARCHITECTURE.md` and `CLAUDE.md` describe the structure
but not the trade-offs. How should decisions be recorded so they stay next to the code and are easy
to review?

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository,
is reviewed with the code in the same commit (or pull request), and has a well-known structure that
records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

Changes to the architecture include a new ADR, and the [ADR index](README.md) lists every record.

## Pros and Cons of the Options

### Nygard-style ADRs

* Good, because the format is short.
* Bad, because it has no standard place for options and their pros and cons (inferred).

### A wiki page outside the repository

* Good, because it is easy to edit in a browser.
* Bad, because it is not versioned with the code and drifts from it (inferred).

### No written records

* Good, because no extra writing is needed.
* Bad, because the reasons for the design stay in people's heads (inferred).

## More Information

This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`.
The first version was written on 2026-12-05 (commit `e607c5f`), and the earliest git evidence for
the decision is that commit. Converted to MADR on 2026-12-06. Decisions made before the records
were backfilled from the code on 2026-12-05 and converted to MADR on 2026-12-06. See the
[ADR index](README.md). MADR: https://adr.github.io/madr/
