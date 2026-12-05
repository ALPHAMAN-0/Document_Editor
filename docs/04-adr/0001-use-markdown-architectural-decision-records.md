---
status: accepted
date: 2026-03-19
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were not written down, so the reasons behind the
current design are hard to recover. Design notes sit at the repository root (`plan.md`,
`ARCHITECTURE.md`, `Auth.md`, `Database.md` and others), and `plan.md` describes a design that
the code does not follow. There was no place that said which choice is current or why it was
made. How should decisions be recorded so they stay next to the code and are easy to review?

## Decision Drivers

* Decisions must be reviewed with the code that implements them.
* Each decision needs a status and a number that other documents can link to.
* The record must show the options and the trade-offs, not only the result.

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the
repository, is reviewed in pull requests with the code, and has a known structure that records
options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

The same commit (or pull request) as an architectural change includes a new ADR, and the
[ADR index](README.md) lists every record. The ADR index is checked by the documentation
checker script that the documentation skill runs.

## Pros and Cons of the Options

### Nygard-style ADRs

* Good, because the format is short (inferred).
* Bad, because it has no standard place for options and their pros and cons (inferred).

### A wiki page outside the repository

* Good, because it is easy to edit without a change to the code (inferred).
* Bad, because it drifts from the code and is not reviewed with code changes (inferred).

### No written records

* Good, because it costs nothing to keep (inferred).
* Bad, because the reasons for the design are lost, and later changes can silently contradict
  earlier plans.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`plan.md`, `ARCHITECTURE.md`, `Auth.md`, `Database.md` (first added 2026-03-19 and 2026-09-06),
and `docs/04-adr/` in the repository. The date above is the earliest git evidence of the design
notes that motivated the decision (inferred); the record itself was written on 2026-12-05. This
record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`. The
original reasoning was not recorded; points marked (inferred) are reconstructed.

See the [ADR index](README.md). MADR: https://adr.github.io/madr/
