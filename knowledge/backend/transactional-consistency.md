# Transactional consistency

## Applicability

Use this guidance when concurrent requests, failures, retries, or coordinated changes could violate important invariants. It applies to state-based and event-sourced systems; it does not prescribe a database, storage abstraction, or distributed architecture.

## Define the consistency boundary

Identify the invariant, its owner, the state needed to evaluate it, and the effects that must succeed or fail together. A domain aggregate describes a model and its invariants; a transactional boundary describes the consistency that a use case requires. Prefer small boundaries, but neither a fixed aggregate count nor a service boundary should override actual correctness requirements.

A single local transaction may be the simplest way to coordinate multiple changes with shared invariants. If an operation spans independent transactional systems, specify intermediate states, failure handling, reconciliation, and any compensation that is genuinely possible. Do not introduce distributed workflows to solve a problem that can be handled in a local transaction.

## Concurrency and failure

Choose concurrency controls according to the invariant: storage constraints, optimistic version checks, locks, isolation, or other appropriate mechanisms. Inspect both reads that inform a decision and writes that publish it. Checking only the versions of independently written records may not protect an invariant based on shared capacity, absence of records, or another concurrent condition.

When a conflict invalidates the assumptions of a decision, reevaluate against current authoritative state rather than republishing a stale result. Make retry limits, refusal, and technical errors meaningful to the caller.

Distinguish a repeated delivery of the same intent from a new intent. Where idempotency is promised, bind execution identity to the relevant scope and request, protect deduplication and the authoritative effect with compatible guarantees, and define the handling of an identity reused with different input. A lost response must not be mistaken for proof that an operation did not commit.

## External effects

A database transaction does not automatically make external interactions atomic. Define how effects are recorded and communicated, what happens on interruption or duplicate delivery, and how uncertain outcomes are reconciled. Durable publication records, idempotent consumers, or compensation may be suitable when justified; do not claim guarantees beyond the participating systems.

## Verification

Exercise competing operations, conflicts, failed commits, interrupted responses, repeated requests, and recovery. Check invariants and all observable effects, not only individual success codes. Verify the guarantees of the actual persistence mechanism as well as deterministic domain tests. An in-memory substitute cannot prove production isolation or durability.

Specify the required consistency first; optimize contention, granularity, and availability with evidence rather than weakening a guarantee implicitly.
