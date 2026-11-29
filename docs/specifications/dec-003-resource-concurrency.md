# DEC-003 — RAM/VRAM Concurrency

**Status:** DRAFT — benchmark required

## Context

The Aether resource manager must prevent language, image, and auxiliary
workloads from destabilizing local execution.

## Decision needed

Approve:

- VRAM safety reserve.
- Maximum active model instances and contexts.
- Language-inference concurrency.
- Foreground/background priority.
- Queue and denial policy.
- Context/token admission policy.
- Heavy image/model transition handoff.
- Cancellation, OOM, and timeout recovery.

## Required evidence

Use measured peak VRAM, host RAM, latency degradation, correctness, and OOM
behavior from the benchmark suite. Limits must be derived from sustained
operation with a safety reserve, not a successful single request.

## User and hardware profile

Resource limits are runtime and hardware profile values, not model judgments.
Users must be able to configure or approve a profile for their own RAM, VRAM,
runtime, image workload, and selected model.

Any admitted default must expose explicit queue, deny, timeout, and OOM
behavior. No numeric safety reserve or final concurrency limit is approved
until the selected local or remote provider profile is benchmarked.
