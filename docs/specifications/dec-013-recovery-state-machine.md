# DEC-013 — Simulation and Presentation Recovery

**Status:** DRAFT — proposed reference policy; approval and implementation
required. This document does not modify the approved contracts or authorize
new state transitions.

## Context and binding constraints

The [foundational decision, section 4.7](../decisions/00001-mvp-decisions.md#47-llm-invocation-and-simulation-recovery)
requires separate Simulation Run, LLM Invocation and Agent Proposal records,
linked by `simulation_run_id`, and preservation of actual model responses.
Completed responses can be reused only while context and relevant versions
remain valid. Incomplete invocations may be retried; committed effects must
not be applied twice.

[Cross-system contracts C2, C4, C9 and C15](cross-system-contracts.md)
require authorized time advancement, epistemic separation, atomic recoverable
simulation, and confirmation before delivered information becomes Player
Knowledge. Inference must not run inside a SQLite transaction. Failure after
commit must not rerun world effects. [Scenario C](mvp-scope.md#scenario-c--long-recovery)
tests this boundary.

## Current implementation evidence and gaps

- [SimulationRunStatus](../../packages/contracts/src/aether/contracts/execution.py)
  currently defines `prepared`, `running`, `completed` and `failed`.
  [TemporalAdvanceService](../../packages/application/src/aether/application/temporal.py)
  persists `running` before committing world effects and `completed` with the
  effects. An ordinary caught failure rolls back the effect transaction and
  records `failed`; a completed result can be replayed.
- The [action flow](../../packages/application/src/aether/application/action_flow.py)
  persists a prepared run separately from its invocation and proposal. A crash
  between these writes can leave a prepared run without a proposal. A process
  crash after the `running` commit can leave a run in `running`; current replay
  reports it as in progress rather than recovering it.
- The action flow can resume narration after a completed simulation and
  redeliver a generated presentation. The
  [action tests](../../packages/application/tests/test_action_flow.py) exercise
  narrator and delivery exceptions and replay-context isolation. They do not
  establish crash recovery or exactly-once delivery across an external
  acknowledgement/commit gap.
- Invocation and proposal records exist, but the action path records its
  invocation after interpretation. Durable in-progress invocations, their
  recovery and complete response/version validation are not established by
  this slice. Deterministic adapters must not be mistaken for proof of
  nondeterministic provider recovery.

These are observations of existing behavior, not approval of it as the final
recovery policy. See also the
[readiness baseline](mvp-readiness.md).

## Alternatives

1. **Rerun the whole operation on any failure.** Simple, but risks repeating
   committed effects or producing a different model response; incompatible
   with the approved contracts.
2. **Require manual repair for every interrupted run.** Avoids automatic
   guesses, but prevents the reference runtime from safely resuming routine
   interruptions without additional operator work.
3. **Proposed: durable checkpoints with explicit reconciliation.** Resume from
   the last verified durable boundary, reuse valid recorded results, and surface
   ambiguous cases rather than assuming success or failure. This needs durable
   state/version evidence and crash-boundary tests.

Option 3 is proposed for review, not approved.

## Proposed reference state model

These are logical states and transitions, not a claim that existing enum
values, tables or APIs already implement them. Final schema and transition
names remain subject to DEC-004/013 and a migration.

| State | Entry condition and durable evidence | Proposed permitted next step |
|---|---|---|
| `prepared` | Authorized request identity, operation, world/timeline and initial state/version are recorded; no world effects committed. | Record or recover invocation/proposal work; validate against current state before execution. |
| `executing` | A verified proposal and execution claim are recorded. World effects are not yet known to be committed. | Atomically commit effects and completion evidence, or reconcile after interruption. Never assume a stale claim means a successful commit. |
| `committed` | Event Ledger, world state, clock and completion/result evidence commit atomically. | Reuse committed results for narration; never apply the effects again. |
| `presentation-generated` | A draft tied to the committed result is durable but not confirmed delivered. | Attempt delivery without adding Player Knowledge; reconcile uncertain delivery before retry. |
| `presentation-confirmed` | Confirmed delivered content and corresponding knowledge/continuity extraction commit together. | Replay the recorded result for the same validated request; do not generate or apply it again. |
| `attention-required` | A failure or interruption cannot be reconciled safely from durable evidence. | Surface the cause and preserve evidence until an explicit, validated recovery decision. |

`attention-required` is not permission to discard or partially apply a
simulation. The operational definition of execution claims, interruption,
budgets, and whether or how an authorized operation may resume is coordinated
with DEC-007/012. A pause must keep world time frozen until a later authorized
operation; opening the application or inspecting a run must not advance it.

## Proposed recovery boundaries

1. **Request identity:** retain enough immutable request/context identity to
   reject a reused run ID for a different operation, world, timeline, player,
   protagonist or input. Define precisely what is hashed and versioned before
   implementation; do not rely on a caller-supplied ID alone.
2. **Inference:** record attempts and status outside any long-lived
   transaction. Persist the actual response or durable reference and its
   context, model, prompt and relevant versions. Reuse a completed response only
   after validating those versions; if an incomplete attempt is retried, record
   a new attempt and do not assume the same output.
3. **Proposal and precommit:** preserve validation and application evidence.
   Revalidate state and version before committing. For an interrupted
   `prepared` or `executing` run, first establish whether the atomic commit
   occurred; if evidence is missing or contradictory, require attention.
4. **Postcommit:** use the persisted confirmed result for narration and retry
   presentation only. Never invoke the simulation again for that committed run.
5. **Delivery uncertainty:** if delivery may have happened but its receipt was
   not durably recorded, do not claim exactly-once delivery or blindly create
   Player Knowledge. A delivery protocol with durable idempotency/receipt
   evidence, or an explicit reconciliation decision, is needed before
   completing confirmation. Partial delivery is a separate unresolved choice.
6. **Extraction:** persist confirmation and knowledge/continuity extraction
   atomically and idempotently for the actually delivered content; generated
   but unconfirmed content is not a discovery.

## Decisions and evidence needed

- Approve or revise the proposed checkpoints, state names and transition
  authority; define how failed and stale-running runs are reconciled.
- Define execution ownership/claim fencing and concurrent recovery behavior
  together with DEC-007/012, without inventing lease duration or retry budgets.
- Define durable response references, context/version identity, retention and
  revalidation, including stale proposals and interrupted provider calls.
- Decide the presentation receipt, partial-delivery and ambiguous-delivery
  policy; do not assume an external delivery is transactional with SQLite.
- Specify migration, backwards compatibility and recovery for legacy records
  that lack required identity or checkpoint evidence.

## Required acceptance evidence

Before approval is considered implemented, tests must inject failures and
restart from durable storage at each boundary: before and after preparation,
invocation/response persistence, proposal validation, execution claim, atomic
world commit, draft persistence, delivery acknowledgement and confirmation.
Tests must prove no duplicate clock, event, resource, presentation or
knowledge effects; no unconfirmed discovery; context/version mismatch rejection;
no repeated inference when a valid response is available; and explicit handling
of unknown delivery. Include concurrent/stale recovery and a full reference
world Scenario C. Existing exception tests are partial evidence only.
