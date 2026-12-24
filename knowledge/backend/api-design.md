# API design

## Applicability

Use this guidance for boundaries between components or applications, including HTTP APIs, local interfaces, and asynchronous protocols. Choose the simplest contract that meets the consumer's needs, operational constraints, and compatibility requirements.

## Contract and authority

Design from supported use cases and consumer-visible behavior. Identify the operation, input representation, semantics, constraints, outcomes, and the component authorized to make the decision. Avoid exposing internal persistence or domain models merely because they are convenient to serialize.

Make identifiers, units, precision, optional values, ordering, and version or freshness information explicit where they matter. Validate inputs at the appropriate boundary. Do not assume a client or another service has applied the same checks; authorization and disclosure are enforced by the responsible component, not inferred from presentation.

Distinguish invalid requests, ordinary domain refusals, stale or conflicting state, and execution failures when consumers need different recovery actions. Choose response and error representations consistent with the protocol, document their meaning, and avoid returning ambiguous success that conceals failure.

## Commands, retries, and previews

Specify whether an operation changes authoritative state or merely queries, validates, estimates, or previews an action. Define retry and idempotency behavior, including the scope of request identity, what counts as an equivalent request, and the response to a conflicting reuse. See [transactional consistency](transactional-consistency.md) for guarantees across failure boundaries.

When a preview and confirmation are separate operations, state what the preview guarantees: an estimate, a conditional proposal, or a reservation. Revalidate conditions as required at confirmation. If the confirmed semantic outcome differs from the accepted terms, follow the contract's conflict or re-confirmation behavior rather than silently substituting a new action. Compare meaningful resolved terms, including accepted outcomes without effects; comparing only optional execution details may miss a material change.

## Compatibility and operational behavior

Treat published contracts as dependencies. Clarify evolution and compatibility expectations; avoid breaking callers through unannounced semantic changes. Introduce versioning, pagination, batching, caching, or asynchronous delivery when a concrete requirement justifies their complexity. Document freshness and invalidation where data can become stale.

Specify relevant timeouts, retries, size limits, resource cleanup, and failure handling. Keep transport-specific details within the interface that owns them.

## Verification

Test from the consumer's perspective: valid and invalid inputs, permission and disclosure boundaries, successful and refused outcomes, stale state, retry conflicts, no-effect cases, and relevant transport failures. Verify actual consumer and provider compatibility rather than relying solely on mocks.

Use [CQRS guidance](../architecture/cqrs.md) for separate read and write responsibilities and [client architecture](../frontend/client-architecture.md) for consumer-side authority and interaction handling.
