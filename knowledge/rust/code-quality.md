# Rust engineering and code quality

## Applicability

This guidance applies to Rust libraries and applications where explicit contracts, semantic types, maintainability, and reliable verification are valuable. Adapt it to existing project conventions and constraints; idiomatic Rust is not a requirement to use any particular architectural pattern or library.

## Modules, APIs, and dependencies

Use ordinary modules, concrete types, and the narrowest useful visibility to make responsibilities and dependencies visible. Keep invariants and the operations that protect them together. Prefer clear error and return contracts over implicit conventions or unrestricted mutation.

Apply [modular architecture](../architecture/modular-design.md) when a boundary is useful. A domain-focused library can often remain independent of networking, storage, and async runtimes. Supply resolved inputs explicitly and perform I/O in application or infrastructure code when that improves isolation. Keep asynchronous behavior at the boundary that actually needs it; do not exclude it when core behavior genuinely requires asynchronous coordination.

Use a separate crate when an independently reusable component, dependency boundary, build concern, or public API justifies it. A workspace need not contain a crate for every conceptual layer or domain system. Avoid unnecessary dependency cycles and avoid adding traits, macros, frameworks, generic dispatch, or bindings before their intended use is clear. Use traits when they express a real contract or provide useful substitution, not merely because a type is public.

## Semantic correctness and maintainability

- Choose names and types that clarify identity, units, precision, and the meaning of values or instants. Use validated constructors or newtypes where they prevent invalid combinations in practice.
- Make relevant arithmetic, ordering, overflow, and atomicity guarantees explicit. Choose representations that match the domain's required precision, rather than assuming that a primitive type is always sufficient.
- Prefer comprehensible control flow and standard facilities when they meet the requirements. Introduce abstractions in response to demonstrated common behavior or an established boundary.
- Distinguish ordinary outcomes and expected refusals from technical errors when useful. Translate errors at the appropriate interface; reserve panics for situations where their behavior is intentional and documented.

Inspect callers and relevant failure paths when changing APIs. An apparently local refactor should not accidentally alter observable behavior, retries, ownership, or dependency direction.

## Documentation and verification

Put caller-facing contracts beside the API. Document constraints, units, side effects, error conditions, and panic conditions where relevant. Describe module and crate responsibilities and explain non-obvious guarantees; keep examples executable where practical.

Select applicable workspace or package checks for formatting, compilation, Clippy, tests, doctests, documentation, and dependency inspection. Use the project's existing commands, toolchain, and warning policy. A documentation presence check does not establish accuracy, and a successful compilation does not establish behavioral correctness.

For behavior and regression evidence, see [behavior-driven testing](../testing/behavior-driven-testing.md). For domain contracts, use [domain modeling](../domain/domain-modeling.md) when appropriate.
