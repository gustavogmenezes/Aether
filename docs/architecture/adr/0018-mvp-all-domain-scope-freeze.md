# ADR 0018 — MVP All-Domain Scope Freeze

## Context

The engine and persistence foundation now represent all major approved domain
families, but a data representation is not equivalent to a functioning MVP.
The project owner explicitly requires all 31 approved validation areas to remain
within MVP scope.

## Decision

Freeze the MVP as one complete local-first reference world in which every
validation 01–31 satisfies four gates:

1. persisted representation;
2. executable behavior;
3. integration with temporal, causal, epistemic, or presentation contracts;
4. domain and end-to-end acceptance tests.

The reference world selects one concrete configuration for each behavior that
requires quantitative policy. Universal architecture remains configurable and
must not absorb those local choices.

The project may defer maximum detail, automatic thresholds, image/audio
execution, alternate world metaphysics, and universal formulas only as
explicitly documented policy gaps. It may not declare a validation out of scope
for the MVP.

## Consequences

- Table-only domain implementations are not treated as complete.
- Phase completion requires integration and acceptance evidence.
- The implementation roadmap must expose a readiness state per validation.
- DEC-001 through DEC-013 are resolved sufficiently for the reference world,
  then preserved as world/provider configuration decisions rather than silently
  omitted.
- The MVP becomes broader in domain behavior but narrower in selected fictional
  content: one reference ruleset, one reference world, explicit scenarios.

## Review criteria

Revisit only through an approved scope ADR identifying which validation would be
removed, the architectural effect, the user-visible impact, and a replacement
release/milestone. No implementation convenience alone can remove a validation.
