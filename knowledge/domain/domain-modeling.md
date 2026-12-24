# Domain modeling

## Applicability

Use domain modeling where business or application behavior contains important, evolving rules. Domain-driven design provides useful concepts for this work; it does not require every application to use aggregates, repositories, or Event Sourcing.

## Vocabulary and ownership

Establish the language used by the people who define the behavior. Distinguish identities, values, facts, actions, outcomes, and invariants. Use terms consistently across the domain, contracts, and behavioral tests.

Place each rule with the concept responsible for enforcing it. Do not duplicate policy across operations that share the same meaning. Keep operation-specific preconditions with the operation. Make domain boundaries explicit when different contexts use similar terminology with different semantics.

When using aggregates, identify their invariants and the consistency boundary required to protect them. Evaluate the required use-case transaction separately using [transactional consistency](../backend/transactional-consistency.md). Avoid constructing an aggregate from an entire object graph merely because objects are related. Expose intentional operations rather than unrestricted access to internal state.

## Decisions and effects

Model a decision using the relevant existing state, typed inputs, and explicit context such as time or resolved parameters. Distinguish the actor's requested action from the rules that decide whether the action is permissible.

Keep domain refusal separate from infrastructure or consistency failure when callers need to respond differently. Do not invent a state change simply to represent a successful operation that requires no effect.

Keep decision-making separate from environment-dependent coordination where that separation makes behavior clearer or easier to verify. External input, configuration, and content are validated inputs to the rules, not a substitute for them. The application coordinates persistence, transport, and other side effects as required.

## Verification

Trace a representative operation through inputs, invariant checks, outcomes, and effects. Verify valid decisions, refusals, boundary values, and which state is allowed to change. Check that callers cannot bypass the intended invariant through an alternative public API.

When Event Sourcing is used, apply [event-sourcing guidance](../architecture/event-sourcing.md) to historical facts, application, and replay. For dependency direction and composition, see [modular design](../architecture/modular-design.md). Neither approach is a prerequisite for domain modeling. For rules that depend on time, see [temporal modeling](temporal-modeling.md).
