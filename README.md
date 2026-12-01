# atto-computational-notebook.atto

Persistent execution sessions, cell dependencies and reactive results with offline-first editing.

## Proof of concept

Restart a session, restore its cells and rerun affected computations after an edit.

## Related proposals

This project covers the scope proposed under `atto-local-first-notebook.atto`.

## Status

This repository currently documents the proposed scope.

<!-- atto-poc-roadmap-v1 -->
## Implementation roadmap

Proposed work, not verified functionality. Preserve existing evidence and holds.

**First executable demo:** Edit a cell and rerun dependent cells only.

### Architecture
- cell model
- dependency graph
- execution adapter
- result cache

Use typed operations, explicit state ownership, bounded queues and replaceable I/O adapters.

### Milestones
1. Define state, operations, errors, package entry point and deterministic reference fixture.
2. Implement the components above and compare the demo against the reference.
3. Add applicable concurrency, cancellation, backpressure, resource bounds and negative tests.
4. Add applicable persistence and networking; exercise interruption, duplication and recovery.
5. Check domain invariants through property tests and bounded model checking or SMT where appropriate; record assumptions and counterexamples.
6. Qualify real guest execution and benchmark throughput, p50/p95/p99 latency, peak memory and allocations on pinned workloads.

### Acceptance
- Results tied to input revision; stale outputs clearly marked.
- Distinguish planned, implemented, executed, host-only, unsupported and NOT_EXECUTED; zero-step CI is not evidence.
- Test applicable Java, Rust, LLVM, Forge, Cranelift, .NET, WASM and JS independently. AOT/zero guest GC are targets where supported; pin source/compiler SHAs and runner receipts.
- Keep reproducible fixtures and report compiler/runtime/library gaps upstream.

Layout: `src/` domain/adapters, `tests/` fixtures, `formal/` models, `bench/` workloads, `docs/` evidence. See [spec](https://github.com/atto-lang/atto-spec) and [POC conformance](https://github.com/atto-poc/atto-poc-conformance).
<!-- /atto-poc-roadmap-v1 -->

<!-- atto-poc-implementation-v2 -->
## Detailed implementation design (proposed)

**Components:** Cell document, dependency graph, evaluation worker, output cache. Explicit ownership, typed interfaces and bounded queues.

### Algorithm and implementation order
Implement pure arithmetic cells and explicit references; invalidate dependents by revision, cancel stale evaluations, sandbox optional side effects and bound outputs.

### Executable acceptance workload
Edit one cell in DAG, compare outputs to clean run, test cycle and canceled evaluation.

### Formal obligations
Incremental equivalence, no stale result publication and explicit effect boundaries. Document bounds, assumptions and counterexamples.

### Benchmark
Reexecution fraction, cell latency and cache memory. Pin source/compiler SHAs, workload and executed runner; measure allocations and peak memory.

### Delivery gates
1. Deterministic Atto fixture and negative tests.
2. Actual guest integration and bounded-resource/failure tests.
3. Formal checks and applicable backend parity; report unsupported and NOT_EXECUTED explicitly. AOT and zero-guest-GC require measured evidence.
<!-- /atto-poc-implementation-v2 -->
