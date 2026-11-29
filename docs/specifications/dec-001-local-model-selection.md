# DEC-001 — Local Model Selection

**Status:** DRAFT — benchmark required

## Context

The approved architecture requires local essential inference, replaceable
capability providers, and engine authority. Concrete models must be selected by
benchmark evidence on the reference hardware.

## Decision needed

Approve capability-to-model mappings containing:

- Capability.
- Candidate model and pinned version.
- Quantization/format.
- Minimum context window.
- Runtime and backend configuration.
- Measured correctness, latency, memory, and failure evidence.
- Fallback/escalation policy.

## Constraints

- Selection is per capability, not necessarily one universal model.
- Essential operation must remain local.
- The domain remains provider-independent.
- A model that violates epistemic, causality, or schema contracts cannot pass on
  speed alone.

## User selection

The repository does not prescribe a model family, parameter count,
quantization, or capability assignment. A user may select an installed local
model or later configure an explicitly opted-in API model. Benchmark evidence
must be recorded for that user's hardware and selected candidate.

No project-wide model selection is made in this draft. A future approved
selection must describe a baseline capability mapping while preserving the
user's ability to choose another compatible provider/model.
