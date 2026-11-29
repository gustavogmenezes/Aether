# MVP Validation Readiness Baseline

**Status:** working baseline, not a release approval.  
**Scope authority:** `mvp-scope.md`; ADR 0018.  
**Roadmap:** M0, with subsequent work tracked against M1-M12.

The cells below assess the *entire requirement* in the corresponding row of
the MVP scope, not the presence of a class or a passing unit test. `P` means
partial evidence exists; `-` means no evidence was established for the full
gate in this baseline. Neither indicates completion. A completed gate requires
evidence against the complete scope requirement; an `A` gate additionally
requires the applicable reference-world cross-domain acceptance scenario.
The links point to examples of current evidence, not an exhaustive audit.

| Validation | R | E | I | A | Existing evidence and remaining work |
|---|---|---|---|---|---|
| 01 Action and presentation | P | P | P | - | [Action flow tests](../../packages/application/tests/test_action_flow.py) cover wait, disclosure, replay, narrator/delivery recovery and replay-context isolation; free-form reference-world action and Scenario A remain. |
| 02 Knowledge and disclosure | P | P | P | - | [Knowledge tests](../../packages/application/tests/test_knowledge_flow.py) cover isolation and delayed transmission; the complete truth-to-presentation Scenario B remains. |
| 03 NPC autonomy | P | P | P | - | [NPC decision tests](../../packages/application/tests/test_npc_decision_flow.py) and [off-screen execution tests](../../packages/application/tests/test_autonomous_simulation.py) cover bounded slices; Scenario A remains. |
| 04 Character genesis | P | P | - | - | [Genesis engine tests](../../packages/engines/tests/test_character_genesis.py) validate supplied distributions; reference-world creation and acceptance remain. |
| 05 Progression | P | P | P | - | [Progression tests](../../packages/application/tests/test_character_progression.py) cover evidenced positive and negative changes, versions and replay; reference-world acceptance remains. |
| 06 Psychology | P | - | - | - | [Character state tests](../../packages/infrastructure/tests/test_character_state_repository.py) cover separation and persistence; evidenced change workflows and acceptance remain. |
| 07 Relationships | P | P | P | - | [Character state tests](../../packages/infrastructure/tests/test_character_state_repository.py) and [NPC decision tests](../../packages/application/tests/test_npc_decision_flow.py) provide directional state and decision-context slices; the full asymmetric-context scenario remains. |
| 08 Goals and plans | P | P | P | - | [NPC decision](../../packages/application/tests/test_npc_decision_flow.py) and [autonomous simulation](../../packages/application/tests/test_autonomous_simulation.py) cover scheduling and execution; complete revision/continuation and Scenario A remain. |
| 09 Perception and cognition | P | P | P | - | [Knowledge engine](../../packages/engines/tests/test_knowledge_engine.py) and [knowledge flow](../../packages/application/tests/test_knowledge_flow.py) cover perceptibility and isolation; full reference scenario remains. |
| 10 Information and communication | P | P | P | - | [Knowledge flow](../../packages/application/tests/test_knowledge_flow.py) and [cultural lifecycle](../../packages/application/tests/test_cultural_lifecycle.py) cover delayed transmission and language barriers; complete rumor/lie scenario remains. |
| 11 Resources and needs | P | P | P | - | [Resource simulation tests](../../packages/application/tests/test_resource_simulation.py) cover reservations, consumption, production and rollback; needs, explicit transfer and cross-domain acceptance remain. |
| 12 Organizations and power | P | P | P | - | [Organization autonomy tests](../../packages/application/tests/test_organization_autonomy.py) cover authority, filtered context and off-screen execution; reference-world cross-domain acceptance remains. |
| 13 Geography and territory | P | P | P | - | [Geography and mobility tests](../../packages/application/tests/test_geography_mobility.py) cover hierarchy, control and journeys; territorial-claim effects and wave B acceptance remain. |
| 14 Culture and society | P | P | P | - | [Collective identity tests](../../packages/application/tests/test_collective_identity.py) cover heterogeneous affiliations and filtered context; reference-world acceptance remains. |
| 15 Ecology and biology | P | P | P | - | [Natural-system tests](../../packages/application/tests/test_ecology_demography_health.py) cover authorized effects and rollback; wave B reference-world acceptance remains. |
| 16 Technology and knowledge | P | P | P | - | [Cultural lifecycle tests](../../packages/application/tests/test_cultural_lifecycle.py) cover transmission, access and technology use; full lifecycle and wave C acceptance remain. |
| 17 Religion and belief | P | P | P | - | [Cultural lifecycle tests](../../packages/application/tests/test_cultural_lifecycle.py) cover belief, metaphysical truth and ritual separation; wave C acceptance remains. |
| 18 Language | P | P | P | - | [Cultural engine tests](../../packages/engines/tests/test_cultural_systems.py) and [lifecycle tests](../../packages/application/tests/test_cultural_lifecycle.py) cover proficiency barriers; wave C acceptance remains. |
| 19 Education | P | P | P | - | [Cultural lifecycle tests](../../packages/application/tests/test_cultural_lifecycle.py) cover opportunity and explicit assessment; wave C acceptance remains. |
| 20 Health | P | P | P | - | [Natural-system tests](../../packages/application/tests/test_ecology_demography_health.py) cover separate health dimensions and authorized effects; medicine, Scenario E and DEC-011 combat boundary remain. |
| 21 Demography | P | P | P | - | [Natural-system tests](../../packages/application/tests/test_ecology_demography_health.py) cover aggregate population changes; wave B reference-world acceptance remains. |
| 22 Justice | P | P | P | - | [Normative lifecycle tests](../../packages/application/tests/test_normative_strategic_lifecycle.py) cover filtered investigation and authority rollback; complete case and wave D acceptance remain. |
| 23 Conflict and diplomacy | P | P | P | - | [Normative engines](../../packages/engines/tests/test_normative_strategic_systems.py) and [lifecycle tests](../../packages/application/tests/test_normative_strategic_lifecycle.py) cover directional and authorized slices; wave D acceptance remains. |
| 24 Media and opinion | P | P | P | - | [Expression tests](../../packages/application/tests/test_expression.py) cover publication and aggregate reception; wave D and epistemic acceptance remain. |
| 25 Arts | P | P | - | - | [Expression contracts](../../packages/contracts/src/aether/contracts/expression.py) and [expression tests](../../packages/application/tests/test_expression.py) provide creative-work state and a public-expression slice; complete arts workflow and acceptance remain. |
| 26 Transport | P | P | P | - | [Mobility tests](../../packages/application/tests/test_geography_mobility.py) cover connected routes, reservations, arrival and rollback; cross-domain reference acceptance remains. |
| 27 Security and crime | P | P | P | - | [Normative lifecycle tests](../../packages/application/tests/test_normative_strategic_lifecycle.py) provide filtered investigation and authority slices; complete security scenario and wave D acceptance remain. |
| 28 Everyday life | P | - | - | - | [Expression contracts](../../packages/contracts/src/aether/contracts/expression.py) represent leisure routines; tier-aware routine execution and acceptance remain. |
| 29 Visual identity | P | P | - | - | [Expression tests](../../packages/application/tests/test_expression.py) cover generated-asset separation; reference identity update, asset policy and acceptance remain. |
| 30 Sonic identity | P | - | - | - | [Expression contracts](../../packages/contracts/src/aether/contracts/expression.py) and [persistence models](../../packages/infrastructure/src/aether/infrastructure/models.py) represent sonic identity; soundscape workflow and acceptance remain. |
| 31 Orchestration and player lens | P | P | P | - | [Tier transition tests](../../packages/application/tests/test_simulation_tiers.py), [temporal tests](../../packages/application/tests/test_temporal_advance.py) and [action tests](../../packages/application/tests/test_action_flow.py) cover separate slices; budgeted long-run orchestration and Scenario D remain. |

## Baseline verification

`python -m pytest packages tools/tests` passed **103 tests** on 2026-11-28,
before the action-recovery changes above. The focused action and knowledge
suite passed **17 tests** after those changes.
These are component and integration evidence, not proof that the reference
world or Scenarios A-E exist or pass. No row above is marked MVP-complete.

## Release prerequisites

- M1 policies remain subject to the open-specification gate in the
  [roadmap](implementation-roadmap.md) and
  [decision register](decision-status-and-open-items.md). Do not fill missing
  mechanics or resource policies by assumption.
- M2 composition and M10 local application are not established by the package
  tests. The reference world and its Scenarios A-E must be authored and run.
- Promote a gate only after recording the relevant implementation and test
  evidence, including causal, temporal, epistemic and recovery checks where
  applicable. Update this baseline as capabilities change.
