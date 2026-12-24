# Modular and hexagonal architecture

## Applicability

Use these principles when software contains distinct responsibilities, meaningful domain rules, or boundaries to external systems. The aim is isolation and predictable change, not a prescribed directory structure, a particular framework, or a fixed number of layers. A small application may need only a few modules.

## Responsibility and dependency direction

- Put policy with the component that owns the corresponding invariant or decision. Keep unrelated concerns out of that component.
- Prefer cohesive modules with explicit, narrow contracts. Hide implementation details and mutable state that callers should not control.
- Keep business rules independent of concrete delivery mechanisms, storage engines, application frameworks, and UI code when practical. Dependencies should point toward the policy they serve rather than making policy depend on its environment.
- Separate decisions from the orchestration that gathers inputs, coordinates effects, and publishes results. A domain operation should not need access to the entire application to exercise its rules.

Hexagonal architecture is one way to express these boundaries. Incoming adapters translate external requests into application operations. Outgoing adapters implement contracts needed to interact with external capabilities. The application or domain defines those contracts according to the policy that needs them; concrete integrations satisfy them.

A port can be a function signature, a data contract, or an interface. Do not create an interface or adapter per type merely to imitate an architectural diagram. Introduce abstraction when it protects dependency direction, supports a meaningful substitution, or captures a demonstrated shared responsibility.

## Evolution and trade-offs

Begin with a cohesive modular monolith when deployment and scaling needs permit. Separate modules first; introduce packages, processes, or services when the resulting isolation pays for its costs.

Before changing a non-trivial boundary, trace the affected invariants, owners, callers, and data flow. Consider the next known use of the component. Prefer a design that supports approved adjacent uses without relocating policy or duplicating rules, but do not implement hypothetical use cases.

Use in-memory adapters or explicit inputs to exercise isolated policy. Verify real integration semantics separately: an in-memory implementation alone does not establish database isolation, transport reliability, or external service behavior.

## Verification

Trace a representative operation from entry point to decision and effect. Check whether each dependency points in the intended direction, whether core behavior can be exercised independently, and whether boundary errors and side effects are translated where they belong. Prefer evidence from actual callers and changes over structural conformance alone.

Isolation can impose translation and coordination costs. Direct coupling can be appropriate for simple, stable, local behavior when no meaningful boundary needs protection. Reassess the trade-off as the system evolves.
