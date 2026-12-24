# Event Sourcing

## Applicability

Consider Event Sourcing when durable business history, reconstruction, auditability, or reasoning about changes over time justify the additional complexity. Do not adopt it solely to use domain events or a particular architectural style. Ordinary state-based persistence may be simpler.

## Decisions, records, and application

With Event Sourcing, authoritative state is reconstructed from recorded events according to the system's history and compatibility rules. A command expresses intent; an event records an accepted fact. Avoid conflating pending work, predictions, and committed facts.

A decision uses explicit state and inputs. It may decline a request or accept it with zero, one, or several effects. Apply recorded events according to their established meaning rather than re-evaluating the original command. Replay should not rerun historical decisions, initiate external side effects, or generate new authoritative facts. Keep speculative execution separate from committed history.

Keep domain payloads distinct from recording or delivery metadata. Where needed, model stream identity, version, execution identity, ordering, causality, and idempotency explicitly. Do not rely on an event type or the number of events in a batch as a substitute for identity.

## Consistency and projections

Define the unit of consistency before choosing the recording mechanism. If several domain changes must succeed or fail together, validate their combined result before publishing the authoritative records with the required atomicity. Make concurrency conflicts, partial failures, retries, and duplicate handling explicit.

Projections represent derived information. Determine whether each projection must be consistent at commit or can be updated asynchronously. For eventual consistency, specify how lag, recovery, duplicates, and ordering are handled. Do not assume that all projections share the same transaction or that every event store offers the required guarantees.

Define how historical records remain interpretable as code and schemas evolve. Snapshots may improve reconstruction performance, but their validity and relationship to the underlying history must be explicit.

## Verification

Verify representative live decisions against their recorded effects and reconstructed state. Exercise no-effect outcomes, refusal, conflicting versions, retries, partial failures, and interrupted reconstruction as relevant. Check that replay is free of new effects, and that projection behavior matches its declared consistency model.

The benefits of Event Sourcing must outweigh operational costs such as schema evolution, history management, debugging, and projection recovery. See [transactional consistency](../backend/transactional-consistency.md) for write guarantees and [CQRS](cqrs.md) for independent read/write model decisions. Event Sourcing does not imply CQRS, a generic command bus, a universal aggregate interface, or a particular storage technology.
