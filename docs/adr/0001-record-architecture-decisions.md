# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is the date this record was written.

## Context
The repository has design notes at the root (`ARCHITECTURE.md`, `plan.md`, `Auth.md`, `Database.md` and others) and a plan that differs from the code. There was no place that recorded why a choice was made, or when. Later changes could silently contradict earlier plans.

## Decision
We record architecture decisions as ADRs in `docs/adr/`, using the format in [template.md](template.md). Accepted ADRs are not rewritten. A change of decision gets a new ADR that supersedes the old one.

## Alternatives Considered
### Alternative 1: Keep the notes at the repository root
- **Pros**: Already in place. No new folder.
- **Cons**: The notes mix plans and facts. They have no status and no dates.
- **Why not**: The root notes do not say which decision is current (inferred).

### Alternative 2: Use a wiki outside the repository
- **Pros**: Easy to edit without a pull request.
- **Cons**: Drifts from the code. Not reviewed with code changes.
- **Why not**: The team rule for these docs is that they live with the code (inferred from the brief for this docs set).

## Consequences
### Positive
- Decisions are reviewed with the code that implements them.
- Each decision has a status and a number that other documents can link to.

### Negative
- Each architectural change needs a new file. This adds a small amount of work.

### Risks
- ADRs can become stale if nobody writes a new one when the code changes. The rules in [docs/README.md](../README.md) address this.
