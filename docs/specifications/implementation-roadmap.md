# Implementation Roadmap — all-domain MVP

**Scope authority:** `mvp-scope.md` and ADR 0018.

This roadmap preserves all 31 approved validations in MVP scope. Current
representation work is not counted as complete until executable behavior,
integration, and end-to-end acceptance evidence exist.

## Readiness terminology

- **R — Represented:** persistence/contracts exist.
- **E — Executable:** a deterministic domain use case/engine exists.
- **I — Integrated:** participates in temporal, causal, epistemic, resource,
  organization, or presentation flow.
- **A — Acceptance-tested:** domain and cross-domain scenario tests pass.

MVP completion requires `R/E/I/A` for every validation.

## Phase M0 — Freeze and baseline

**Deliverables**

- Approved `mvp-scope.md`.
- ADR 0018 scope freeze.
- Validation readiness matrix.
- Reference-world product requirements.
- Package dependency and ownership map.

**Status**

- Architectural/domain foundation is implemented through migration 0016 and
  the provider boundary through ADR 0017.
- Domain scope remains all 31 validations.
- Completion is not claimed from representation alone.
- The [validation readiness baseline](mvp-readiness.md) records current partial
  evidence and outstanding acceptance work.
- The [M0 baseline](m0-baseline.md) documents reference-world requirements and
  package ownership/dependencies. M0's documentation deliverables are complete;
  this does not approve M1 policies or imply MVP implementation completion.

## Phase M1 — Reference decisions

Resolve enough DEC policy to build the single reference world:

1. Provider and model capability configuration (DEC-001/002/003).
2. Event budgets/concurrency/interruption policy (DEC-007/012).
3. Recovery state machine (DEC-013).
4. Reference-world temporal policy (DEC-008).
5. Explicit/manual canonization workflow and asset policy (DEC-005/009).
6. Reference narrative evaluation suite (DEC-010).
7. Explicit tier-transition policy (DEC-006).
8. Reference Combat Ruleset (DEC-011).

Each decision records alternatives, consequences, configuration boundaries,
and tests. Local machine benchmark observations never become universal model
judgments.

The [DEC-013 recovery draft](dec-013-recovery-state-machine.md) is an M1
proposal for review; the recovery state machine remains unapproved.

## Phase M2 — Executable composition root

Create the product runtime:

- Configuration loader and provider capability mapping.
- Local data directory and migration bootstrap.
- Repository/unit-of-work wiring.
- Engine registry and scheduled-event resolver registry.
- Application services for all MVP use cases.
- Session and world loading.
- Pause/recovery controls.
- Structured logging and explicit provider failures.

Acceptance: the process starts locally from one configuration, initializes
migrations, loads the reference world, and can resume a session.

## Phase M3 — Domain activation wave A: agency

Raise validations 01–10 from representation to `R/E/I/A`:

- Action/Narration cycle and focalized disclosure.
- Contextual NPC autonomy.
- Character genesis and evidence-based progression.
- Psychology, relationships, motives, goals, plans.
- Perception, memory, communication, and delayed knowledge.
- Full context assembly per agent role.

Acceptance: Scenario A demonstrates player time consumption, multiple NPC
decisions, off-screen action, filtered knowledge, narration, and retry/recovery.

## Phase M4 — Domain activation wave B: material world

Raise validations 11–15 and 21:

- Resources, needs, and explicit transfers.
- Organization authority and internal conflict.
- Geography, territory, routes, infrastructure.
- Culture/social groups.
- Ecology, species, population cohorts, demography.
- Health and species-aware conditions.
- Travel through authorized intervals.

Acceptance: an organization-led journey consumes shared resources, moves
through controlled territory, changes an ecological/population state, and
creates causal health/resource events without disclosing hidden outcomes.

## Phase M5 — Domain activation wave C: knowledge institutions

Raise validations 16–20:

- Knowledge/technology lifecycle.
- Religion, metaphysics, and individual belief.
- Diegetic language and translation barriers.
- Education opportunities and explicit assessment.
- Health/medicine integration with conditions and infrastructure.

Acceptance: a knowledge item crosses language, education, resource, institution,
and location constraints; a selected recipient acquires explicit Character
Knowledge while other characters do not.

## Phase M6 — Domain activation wave D: law, strategy, and public systems

Raise validations 22–28:

- Jurisdiction, cases, filtered evidence, proceedings, sanctions.
- Directional diplomatic relations and non-linear strategic changes.
- Public publication and aggregate reception.
- Creative works and censorship.
- Transport integration.
- Security, intelligence, crime, and non-combat resolution.
- Routines, leisure, and everyday life.

Acceptance: a public allegation triggers investigation, legal, security,
media, diplomatic, and organizational activity, with restricted evidence and
asymmetric receptions.

## Phase M7 — Combat boundary and health integration

Raise validation 20 plus the DEC-011 dependencies:

- Implement the reference Combat Resolution Ruleset only after DEC-011 approval.
- Tactical Combat Resolution emits typed outcomes.
- Health resolves medical conditions.
- Progression records long-term injury/learning evidence.
- Narrator receives only confirmed perceptible outcomes.

Acceptance: Scenario E passes, including injury, consciousness, capacity,
death/survival as separately represented results.

## Phase M8 — Multimodal and canonization

Raise validations 25, 29, and 30:

- Creative/visual/sonic canonical identity.
- Current visual/sonic state.
- Optional generated image/audio references.
- Asset versioning/retention under DEC-009.
- Manual Level 0–3 canonization and approval.
- No generated asset replaces canonical data.

Acceptance: identity changes and generated references preserve provenance;
structural canon requires explicit approval.

## Phase M9 — Orchestration, abstraction, and long-run simulation

Raise validation 31:

- Global, regional, local, and immediate resolution layers.
- Explicit Tier 1/2/3 transitions and materialization.
- Aggregate-to-individual continuity.
- Long authorized intervals with operational budgets.
- Safe suspension when budgets expire.
- Recovery without discarded events or repeated effects.

Acceptance: Scenario D completes an “all-domain day” at multiple resolution
levels.

## Phase M10 — Local application

Deliver the local executable:

- FastAPI service.
- React/TypeScript web interface.
- Provider/model configuration.
- World/session selection.
- Narrative interaction.
- Explicit temporal controls.
- Recovery/status UI.
- Reference-world import and authoring flow.

No mandatory external service or model credential is permitted.

## Phase M11 — MVP hardening

- 31-validation acceptance matrix at `R/E/I/A`.
- Cross-package contract tests.
- Long-running SQLite and recovery tests.
- Migration upgrade tests.
- Provider timeout, cancellation, queue, and OOM tests.
- Narrative/epistemic regression suite.
- RAM/VRAM profile verification on chosen user hardware.
- Reference-world scenario replay.
- Packaging/startup documentation.

## Phase M12 — Release gate

The MVP is releasable only when:

1. Every validation row is `R/E/I/A`.
2. Scenarios A–E pass.
3. Every remaining DEC item is either approved, or the reference world has a
   documented narrower policy that does not violate the universal contract.
4. No mandatory external provider is required.
5. All critical recovery paths are tested.
6. The user can choose/configure a compatible local model provider.

## Open-specification gate

Implementation must never infer DEC-001 through DEC-013 values merely to
finish a phase. A phase is blocked when the missing choice changes mechanics,
authority, resources, canon, timing, recovery, or narrative correctness.

See `mvp-scope.md`, `decision-status-and-open-items.md`, and
`../decisions/00001-mvp-decisions.md`.
