# Frontend client architecture

## Applicability

Use these principles for interactive clients, particularly those that integrate with a separate application or server. They apply across UI frameworks; framework-specific component, routing, and rendering choices remain project decisions.

## State ownership and rendering

Distinguish shared application or session state from route, component, and renderer-local state. Keep a single owner for each state concept where practical; derive presentation from that state instead of maintaining competing representations without a reason.

Use explicit contracts and consistent identities, units, coordinate transforms, and conversions at the boundaries that need them. Manage the lifecycle of subscriptions, timers, network requests, and renderer resources. Preserve behavior across mounting, unmounting, navigation, hydration when applicable, and resizing when relevant.

Keep visual interpolation and animation separate from authoritative decisions. Responsive presentation should not silently change the underlying application state. Optimize rendering without weakening interaction semantics.

## Client and server authority

Follow the actual application contract; see [API design](../backend/api-design.md) for shared provider and consumer obligations. When the server is authoritative, the client displays disclosed state and requests operations; tentative local predictions or previews are not committed results. Do not duplicate business policy in the UI as an alternative authority. Local validation can improve feedback, but authoritative validation remains necessary.

Handle ordinary domain refusal separately from transport and infrastructure failures where the contract permits. Preserve request identity and retry semantics. Prevent stale asynchronous responses from replacing newer state or leaving invalid action feedback visible. Revalidate or invalidate previews when the contract requires it.

An optimistic update is suitable when the contract and reconciliation behavior support it. Make pending, rejected, and confirmed outcomes understandable. Do not treat cached, inferred, simulated, and authoritative data as interchangeable.

Keep mocks, fixtures, and simulation-only controls separate from live integration paths. If the interface contract is insufficient for the intended interaction, raise the gap rather than silently redefining the protocol or inferring information the server has not provided.

## UX continuity

Treat owner-validated experience as a regression constraint alongside functional contracts. Preserve accepted interaction patterns and experiential qualities such as readability, orientation, discoverability, feedback, and continuity across views. This does not freeze implementation, layout, or visual styling: alternative designs are welcome when they preserve the relevant qualities or explicitly replace them with an approved alternative.

Before a UX iteration, identify:

- **Preserve:** accepted behavior and experiential qualities that should remain intact, using the relevant revision, acceptance criteria, playtest observations, or other evidence.
- **Improve:** the specific problem or quality targeted by the iteration.
- **Change:** material departures from the accepted experience, their rationale and trade-offs, to be approved before implementation.
- **Verify:** how the new behavior and preservation of the accepted experience will be assessed.

Keep this record proportionate; a small change may need only a few lines in the existing checkpoint record. Distinguish explicit owner validation from assumed preferences or merely existing behavior. If acceptance is ambiguous, clarify the relevant baseline instead of treating every existing detail as immutable or silently replacing it.

Compare affected interactions with the accepted baseline under representative, comparable conditions. Combine deterministic regression tests for observable behavior with manual inspection or playtesting for experiential qualities that tests cannot establish. Report differences, including unintended deterioration outside the original target. Do not claim that usability or perceptual quality has been preserved solely because functional tests pass.

When a material change to the experience is intentional, seek the owner's decision under the [core methodology](../../core/methodology.md#delivery-lifecycle) and record the new accepted baseline after acceptance. An unresolved regression should be corrected or explicitly dispositioned, not silently absorbed into the specification.

## Verification

Test observable interactions and state transitions, deterministic transformations, and contract handling. Include relevant loading, failure, stale response, retry, and navigation cases. Check affected mock and real paths independently; a mock is not proof of correct integration.

Use framework-appropriate component and integration tests, type checking, linting, and production builds as applicable. Inspect actual rendered behavior when changes affect visual quality or usability; exercise representative devices or viewport sizes and input modes if relevant. Record checks not performed rather than inferring them from passing unit tests.

Keep the chosen state and rendering abstractions proportional to the complexity of the client. A simple local interface may not need shared session management, separate renderer components, or sophisticated reconciliation.
