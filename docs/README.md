# Aether Documentation

## Architectural documents

| Document | Purpose |
|---|---|
| Architecture Specification | Product vision, principles, layers, technologies, and architectural limits |
| Domain & Data Model Specification | Domains, entities, states, events, timelines, and persistence |
| Simulation & Narrative Flow Specification | Action cycle, temporal advancement, simulation, commit, and presentation |
| Agent & Context Specification | Agent roles, autonomy, context, knowledge, and focalization |

## Cross-system specifications

`specifications/cross-system-contracts.md` gathers invariants that span multiple subsystems and prevents each engine from interpreting the same rules independently.

## Decision records

`decisions/00001-mvp-decisions.md` is the approved foundational decision record. `decisions/00002-model-decisions.md` is the approved operational model record. Both are part of the mandatory reading hierarchy; their derived technical specifications remain subject to dedicated analysis, benchmarking, and approval.

The MVP scope is frozen in `specifications/mvp-scope.md`: all 31 validations
must become represented, executable, integrated, and acceptance-tested.
`specifications/implementation-roadmap.md` defines the delivery sequence and
release gate. `specifications/mvp-readiness.md` tracks the current evidence and
remaining acceptance work for each validation. `specifications/m0-baseline.md`
collects the reference-world product requirements and package boundaries.
`specifications/dec-013-recovery-state-machine.md` proposes a recovery policy
for review; DEC-013 remains open.

Operational model selection is governed by
`specifications/operational-model-benchmark.md` and the draft records
`specifications/dec-001-local-model-selection.md`,
`specifications/dec-002-model-lifecycle.md`, and
`specifications/dec-003-resource-concurrency.md`. These records remain drafts
until benchmark evidence is collected and approved.

Benchmark outputs belong to the hardware, model, runtime, and configuration
that produced them. They are evidence for user selection, not permanent
repository-wide judgments about a model family. Compatible local models and
services remain user-selectable; future API providers require explicit opt-in.

## Validations

Each validation is recorded individually. The status `APPROVED` indicates an approved decision. Traceability notes identify records reconstructed from preserved summaries and decisions rather than a complete original transcript.

## Conventions

- `MUST` / **MUST**: mandatory requirement.
- `SHOULD` / **SHOULD**: strong architectural recommendation, subject to justification.
- `MAY` / **MAY**: optional capability.
- `PENDING` / **PENDING**: not approved or not yet sufficiently defined.
