# vc-stage3-delphi

**Scaled Video Club — Stage 3: Delphi**

Part of the [Scaled Video Club](https://github.com/scaledVideoClub) project.
A video rental system built across 7 stages, each reflecting the tools and practices of its era.

---

## Stage Overview

| Field | Value |
|-------|-------|
| Stage | 3 of 7 |
| Stack | Delphi |
| Paradigm | Separation of concerns |
| Constraint | Stock (physical copies) |
| Environment | Windows native (VM) |

---

## What Is New in This Stage

- Explicit separation of UI, business logic, and data access
- Listings with filters (genre, availability)
- Movie detail screen (full info view)

---

## Development Strategy

This stage reflects late-1990s / early-2000s practices where structured process
was becoming standard in professional shops, but was not yet automated.

### Spec-Driven Development
Full spec written and reviewed before implementation: PRD, domain model, tech spec.
Each spec section must be signed off (self-sign is fine) before the next is written.
Architecture decisions documented in `decisions.md` before code is produced.

### Testing
Test plan written before implementation begins. Tests still executed manually.
No automated framework — Delphi had DUnit, but it wasn't yet mainstream practice.
Edge cases must be explicitly listed in `test_cases.md` before coding starts.

### Code Review
Semi-formal CR using a Claude reviewer skill (see `/docs/cr-process.md`).
Claude reviews paradigm correctness and spec compliance — not syntax.
All features reviewed before merging to `main`.

### Version Control
CVS and early SVN were the norm. Branching existed but was heavyweight.
Use a `dev` branch for active work. Merge to `main` at feature completion.
No PR process — merge is manual. `main` must always be stable.

### Docs & Jira
Jira epics, stories, and subtasks defined before implementation.
Each story linked to the merge commit that closes it.
`setup.md` and `run.md` written before the stage is closed.

---

## Repository Structure

```
/specs/
  prd.md
  domain.md
  tech.md
  test_cases.md
/src/
  [Delphi project files]
/docs/
  setup.md
  run.md
  decisions.md
  retrospective.md
  cr-process.md
CLAUDE.md
README.md
```

---

## Forbidden Concepts

The following must not appear in this stage, even if they seem natural:

- No manual memory management (Stage 4)
- No service/repository pattern as a formal architecture (Stage 5)
- No unit test frameworks or TDD (Stage 4+)
- No web interfaces, REST APIs, or HTTP (Stage 6+)
- No CI pipelines or automated checks (Stage 5+)

---

## Definition of Done

- [ ] All PRD flows work end-to-end (demonstrable in the Delphi environment)
- [ ] All test cases in `test_cases.md` pass (executed manually)
- [ ] All features merged from `dev` to `main`
- [ ] `docs/setup.md`, `run.md`, `decisions.md` are complete
- [ ] `docs/retrospective.md` is written

---

*See [vc-project](https://github.com/scaledVideoClub/vc-project) for the master context and full stage map.*
