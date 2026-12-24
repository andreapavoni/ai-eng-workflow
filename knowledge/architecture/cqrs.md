# Command Query Responsibility Segregation

## Applicability

Consider CQRS when write behavior and read requirements have meaningfully different responsibilities, representations, or performance needs. Separate write and read models only as far as the benefits justify the mapping, consistency, and maintenance costs. A straightforward data-centric application may be better served by a single model.

CQRS does not require Event Sourcing, separate databases, messaging infrastructure, or distributed services. A single process and datastore can support distinct command and query paths.

## Commands and queries

A command expresses an intent that may change authoritative state. The write side owns decision-making, invariant enforcement, and the required consistency boundary. It can accept an intent without changing state, refuse it, or fail for a technical reason. An operation's outcome should be useful to its caller without requiring every command to return an entire read model.

A query retrieves or derives information without changing authoritative business state. Its representation should serve the consumer's needs. Avoid forcing domain models to double as presentation or reporting models where their requirements differ.

Use explicit contracts to separate these paths. Read models should not become an alternative authority for deciding writes: information obtained from a query may be incomplete, stale, or subject to a different visibility policy. Revalidate relevant conditions through the write path.

## Read models and consistency

Select the simplest suitable read mechanism: a direct query, computed view, or maintained projection. If a separate projection is needed, define its source, update boundary, consistency guarantees, and recovery strategy.

Synchronous updates may provide transactional consistency where needed and supported; asynchronous updates may introduce lag and ordering or duplicate-delivery concerns. Define what readers observe after a successful command, how they detect stale or unavailable data, and whether read-your-writes guarantees are necessary. Do not equate command acceptance with immediate visibility in every read model.

Keep projection-specific denormalization and formatting out of domain policy. Define rebuild behavior when a projection is reconstructible from an authoritative source; do not assume all read models are disposable.

## Verification

Trace a representative command and query from their callers to their respective authorities. Verify write rejection and accepted effects, the declared freshness of reads, and relevant update, failure, reordering, and recovery cases. Use [transactional consistency](../backend/transactional-consistency.md) for write boundaries and [Event Sourcing](event-sourcing.md) for event-backed reconstruction when applicable.

Introduce generic handlers, a command bus, separate services, or physical storage boundaries only when concrete use cases warrant them.
