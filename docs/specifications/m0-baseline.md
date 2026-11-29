# M0 Baseline: Reference World and Package Boundaries

**Status:** baseline for planning, not approval of a fictional setting, ruleset,
or unresolved technical policy.

The approved [MVP scope](mvp-scope.md) and
[ADR 0018](../architecture/adr/0018-mvp-all-domain-scope-freeze.md) are the
authority for scope. This document collects M0 product requirements and
observed package boundaries; it does not change those contracts. Implementation
status and evidence are tracked separately in [mvp-readiness.md](mvp-readiness.md).

## Reference-world product requirements

The MVP needs one authored, playable reference world with an approved,
world-specific ruleset. It is not a universal template for other worlds. Its
content and configuration must support all 31 validation requirements in
[MVP scope section 5](mvp-scope.md#5-domain-acceptance-matrix), including:

| Requirement | Required reference-world content or capability | Scope trace |
|---|---|---|
| World history and place | Pre-player history; a region, settlement, neighborhood, points of interest, infrastructure, territory and connected routes. | [Reference world](mvp-scope.md#4-reference-mvp-world), validations 13 and 26 |
| Autonomous inhabitants | Characters and populations across tiers 1/2/3; identities, relationships, motives, plans, organizations, authority and competing interests. | Reference world; validations 03-08, 12, 21 and 31 |
| Material and natural systems | Configured resources, ecology, species, population cohorts, life cycles and health conditions that can participate in authorized events. | Reference world; validations 11, 15, 20 and 21 |
| Knowledge and society | Culture, religion, language, education, technology, institutions and public communication, with distinct individual knowledge and belief. | Reference world; validations 02, 09-10 and 14-19 |
| Law and public life | Laws, security, diplomacy, strategic conflict, public information, creative work, leisure, and visual and sonic identity. | Reference world; validations 22-25 and 27-30 |
| Action and disclosure | A player can submit input and receive focalized narration based on confirmed results; hidden and off-screen activity is disclosed only through valid channels. | Reference world; validations 01-03, 09-10 and 31 |
| Combat boundary | At least one combat-capable encounter whose tactical resolution uses the approved reference Combat Resolution specification once DEC-011 is complete; health and progression remain separate. | Reference world; validation 20 and Scenario E |
| Local operation | A local executable with world/session selection, explicit temporal controls, recovery/status and user-selectable compatible local inference. No external service or credential is mandatory. | MVP invariants; [M2 and M10](implementation-roadmap.md#phase-m2--executable-composition-root); [release gate](implementation-roadmap.md#phase-m12--release-gate) |

These are content and product requirements, not evidence that the world or its
runtime exists. World names, inhabitants, history, concrete rules, model choices,
budgets, timing and other unresolved policies are not selected here. The
[open-decision register](decision-status-and-open-items.md) and
[M1 roadmap](implementation-roadmap.md#phase-m1--reference-decisions) govern
the decisions needed to fill those gaps.

### Acceptance obligations

The reference-world suite must demonstrate all five scenarios in
[MVP scope section 6](mvp-scope.md#6-cross-domain-acceptance-scenarios):

- **A:** a time-consuming player action and multiple off-screen plans with
  appropriately filtered disclosure.
- **B:** conflicting truth, rumor, law, doctrine and public statement, with
  restricted transmission and no narrator leakage.
- **C:** committed world effects followed by narrative or provider failure,
  resumed without duplicate events or resources.
- **D:** an authorized all-domain day across the resolution levels and domain
  families named in the scope.
- **E:** tactical combat, health consequences, progression evidence and
  focalized narration through their separate boundaries.

Acceptance requires the exact scope criteria and domain-specific tests, not
just these summaries. Existing component tests do not establish that the
reference-world scenarios pass.

## Package ownership and dependency map

This is an inventory of the current monorepo, not a proposal to introduce new
dependencies. Cross-package imports below were checked in package `src` Python
files; they describe direct source imports, not independently distributed
packages or all transitive dependencies. Each package's linked `AGENTS.md`
contains its local instructions.

| Owner | Responsibility | Current direct Aether imports |
|---|---|---|
| [contracts](../../packages/contracts/AGENTS.md) | Shared value contracts, identifiers and status types. | None |
| [domain](../../packages/domain/AGENTS.md) | Domain invariants, errors and ports. | contracts |
| [engines](../../packages/engines/AGENTS.md) | Deterministic algorithms and rule resolution. | contracts, domain |
| [application](../../packages/application/AGENTS.md) | Use cases, orchestration and transaction boundaries. | contracts, domain, engines |
| [agents](../../packages/agents/AGENTS.md) | Contextual agent adapters using provider ports. | contracts, domain |
| [infrastructure](../../packages/infrastructure/AGENTS.md) | Persistence, migrations support and provider adapters. | contracts, domain |

`migrations/` owns Alembic migration scripts, and `tools/` contains the local
model benchmark and its tests; neither is an additional bounded package in
the current packaging configuration. Package tests live under their respective
`tests/` directories and may import other packages for integration.
`pyproject.toml` packages the six contexts together and declares the shared
Python dependencies.

The architecture reserves presentation for API/interface responsibilities;
there is currently no presentation package in `packages/`. The M2 composition
root and M10 application remain roadmap deliverables, not existing packages.
Domain rules stay out of adapters and UI, and dependencies on persistence and
providers cross the domain/application ports rather than coupling domain rules
to infrastructure.

## M0 handoff

M0 deliverables are the [approved scope](mvp-scope.md),
[ADR 0018](../architecture/adr/0018-mvp-all-domain-scope-freeze.md), the
[readiness baseline](mvp-readiness.md), and the requirements and package map
above. This handoff completes the M0 documentation baseline only; M1
decisions, reference-world authoring, implementation, and release acceptance
remain open.
