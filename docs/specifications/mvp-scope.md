# MVP Scope Freeze

**Status:** APPROVED by project-owner direction on 2026-11-28

## 1. Purpose

This document freezes the Aether MVP scope. The MVP must include functioning,
integrated behavior for all 31 approved validation areas. It is not acceptable
to ship an MVP that treats any validation as documentation-only, placeholder
scope, or unrelated future feature.

The MVP is one coherent reference world and one playable vertical experience.
It does not implement every possible world rule, species, social system,
fictional technology, language, organization, or tactical mechanic. Domains
operate through explicit contracts and at least one approved, testable
scenario.

## 2. Meaning of “functioning”

A validation is functioning only when all four gates are satisfied:

1. **Represented**
   - Required objective state, authored definitions, and relevant provenance are
     persistable.
2. **Executable**
   - At least one deterministic use case or engine resolves the domain.
3. **Integrated**
   - The domain participates in authorized temporal processing, causality,
     knowledge filtering, or another approved cross-system boundary.
4. **Acceptance-tested**
   - A domain test and end-to-end scenario prove the approved behavior,
     idempotency/recovery where relevant, and no forbidden epistemic leakage.

Database tables alone do not satisfy this definition. A static record without
an executable workflow is represented, not functioning.

## 3. MVP invariants

All 31-domain integration must preserve:

- SQLite as transactional authority.
- World autonomy during explicitly authorized temporal operations only.
- Objective World State separated from Character Knowledge, Player Knowledge,
  Narrative State, and canonical content.
- Deterministic engine authority over mechanical consequences.
- LLM/provider proposals and narration behind replaceable adapters.
- Idempotent, atomic, recoverable execution.
- Causal Event Ledger records for consequences.
- Configurable world rules rather than universal fictional assumptions.
- Literary, focalized presentation based on confirmed persisted results.
- User-selectable local or explicitly opted-in API inference providers.

## 4. Reference MVP world

The MVP uses one authored reference world with an approved ruleset. The world
must contain:

- Pre-player history.
- At least one region, settlement, neighborhood, and several points of
  interest.
- Infrastructure, routes, and route-dependent travel.
- Characters and populations across Tier 1/2/3.
- Organizations with resources, authority, goals, and competing interests.
- Culture, religion, language, education, and public communication.
- Ecology, species, populations, natural resources, and health conditions.
- Technology, institutions, laws, security, diplomacy, and strategic conflict.
- Creative works, leisure routines, visual/sonic identity, and generated-asset
  references.
- Hidden events and off-screen processes that become known only through valid
  channels.
- At least one combat-capable encounter, resolved through the approved
  Combat Resolution specification when DEC-011 is complete.

The reference world is not a model for all worlds. Its choices are local ruleset
content, not universal Aether assumptions.

## 5. Domain acceptance matrix

| No. | Domain | MVP functioning requirement |
|---:|---|---|
| 01 | Action, simulation, presentation | Submit free-form input; create validated proposal; advance authorized time; commit; present confirmed result; recover/replay safely. |
| 02 | State, knowledge, disclosure | Demonstrate hidden truth, filtered Character Knowledge, delivered Player Knowledge, and non-authoritative Narrative State in one scenario. |
| 03 | Contextual NPC autonomy | NPC decides from isolated context and acts off-screen during authorized time. |
| 04 | Character genesis | Create a valid reference-ruleset character through supplied creation data and deterministic validation. |
| 05 | Progression | Apply one positive and one negative evidence-linked change with versioned history. |
| 06 | Psychology | Personality, emotional state, behavior, and identity change independently only through evidenced workflows. |
| 07 | Relationships | At least two directional, asymmetric, multidimensional relationships influence supplied decision context. |
| 08 | Goals and plans | Active hierarchical goals schedule, execute, revise, fail, and continue without protagonist control. |
| 09 | Perception and cognition | Perceptible and non-perceptible event cases produce filtered knowledge outcomes. |
| 10 | Information and communication | Delayed message/rumor/lie is sent, arrives, is interpreted, and affects only recipients. |
| 11 | Resources and needs | Plans reserve, consume, produce, transfer where explicitly allowed, and fail on insufficient resources. |
| 12 | Organizations and power | Membership, governance, formal authority, informal influence, and shared resources participate in off-screen plans. |
| 13 | Geography and territory | Location, ownership, control, infrastructure, and routes affect a journey and territorial claim. |
| 14 | Culture and society | A character holds multiple heterogeneous affiliations and context filters them without deterministic stereotyping. |
| 15 | Ecology and biology | A configured natural process changes habitat/population/resource state through authorized time. |
| 16 | Technology and knowledge | A knowledge/technology lifecycle moves through explicit states and access prerequisites. |
| 17 | Religion and belief | Individual belief, religious organization, ritual, and objective metaphysics remain separate. |
| 18 | Language | Diegetic language and proficiency affect one communication or translation path. |
| 19 | Education | An opportunity leads to an explicit assessment outcome without automatic mastery. |
| 20 | Health | A physical condition changes independently of consciousness, action ability, and combat outcome. |
| 21 | Demography and life cycles | A configured aggregate population/lifecycle event changes cohort state without individualizing everyone. |
| 22 | Justice | A jurisdiction/authority-checked case advances through investigation/proceeding/sanction with filtered evidence. |
| 23 | Conflict and diplomacy | A treaty/relation/strategic conflict changes through explicit, non-linear authorized state transitions. |
| 24 | Media and opinion | Public statement and aggregate reception persist without becoming objective truth or automatic Character Knowledge. |
| 25 | Arts and expression | A creative work has creator, context, style, audience, influence, and optional censorship. |
| 26 | Transport and mobility | A journey follows connected route segments, reserves resources, and changes positions at arrival. |
| 27 | Security and crime | Threat/investigation/intelligence resolution follows an explicit non-combat or authorized enforcement path. |
| 28 | Everyday life | NPC routines and leisure operate at Tier 1/2/3 without requiring mechanical reward. |
| 29 | Visual identity | Canonical visual traits, current state, and generated assets remain distinct through one update/generation reference. |
| 30 | Sonic identity | Sonic traits/soundscape and diegetic/extradiegetic distinction are persisted; audio execution is optional. |
| 31 | Orchestration and player lens | A long authorized interval resolves global/regional/local activity while narrative focalization presents only relevant, known experience. |

## 6. Cross-domain acceptance scenarios

The MVP completion suite must include:

### Scenario A — Player action and off-screen autonomy

- Player waits/travels/studies.
- Multiple NPC and organization plans execute.
- Resource, ecological, media, and legal consequences may occur.
- Player sees only perceptible or subsequently transmitted results.

### Scenario B — Epistemic conflict

- World truth differs from rumor, law, doctrine, and public statement.
- A false or restricted claim reaches selected characters only.
- Narrator does not expose the objective truth.

### Scenario C — Long recovery

- Simulation commits world effects.
- Narrative or provider failure follows.
- Presentation resumes without duplicate events/resources.

### Scenario D — All-domain day

- A reference day touches action, NPC, organization, territory, travel,
  population, ecology, law, security, culture, communication, media, art,
  leisure, and multimodal identity through explicit authorized events.

### Scenario E — Combat boundary

- Combat Resolution produces tactical outcome states.
- Health separately resolves medical consequence.
- Progression separately records longer-term evidence.
- Narrator presents only confirmed focalized results.

## 7. Unresolved decisions that block MVP completion

The following must be approved through specifications/ADRs before the
corresponding functionality is declared complete:

- DEC-001/002/003: provider capability mapping, model lifecycle, and runtime
  resource/concurrency profiles chosen by the user/hardware.
- DEC-005: automatic canonization thresholds. Manual Level 0–3 flow may ship.
- DEC-006: automatic tier promotion thresholds. Explicit tier transitions may
  ship.
- DEC-007: operational simulation budgets and pause/resume policy.
- DEC-008: reference-world temporal/paradox policy.
- DEC-009: generated-asset retention/versioning/removal policy.
- DEC-010: narrative quality/evaluation suite.
- DEC-011: Combat Resolution formulas/action economy.
- DEC-012: event concurrency/interruption/conflict algorithm.
- DEC-013: remaining detailed recovery state machine and state transitions.
- DEC-004: complete physical schema/constraints only for any remaining feature
  that cannot reuse the current normalized/JSON pattern.

These open items do not permit dropping a domain. They require narrowing the
MVP to one explicit reference-world policy while the universal representation
remains configurable.

## 8. MVP exclusion boundary

Excluded from the first playable MVP:

- Maximum-detail continuous simulation of every population member.
- Every possible world ruleset.
- Automatic quantitative learning, economics, culture, ecology, or conflict
  optimization.
- Universal combat formulas before DEC-011.
- Mandatory heavy image/audio models.
- Cloud synchronization or mandatory external APIs.
- Automatic canonization of structural changes.
- Fine-tuning, LoRA, or mandatory specialized model training.

Exclusion from the first vertical scenario is not an exemption from the
31-domain acceptance matrix.
