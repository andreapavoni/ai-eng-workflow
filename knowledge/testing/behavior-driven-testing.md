# Behavior-driven testing

## Applicability

Use behavior-oriented tests when a change has observable outcomes that can be verified reliably. BDD and TDD techniques are useful tools, not mandatory ceremonies or an obligation to use a particular syntax or test framework.

## Scenario design

Derive scenarios from agreed behavior and its acceptance criteria, not from assumptions about implementation internals. Include representative successful cases, boundary conditions, refusals, and meaningful failure paths. Prefer assertions against observable results and invariants.

Keep fixture setup, the operation under test, and expected results distinguishable. Use helpers to remove irrelevant repetition, not to conceal what is being exercised. Compute or derive expected outcomes independently of the implementation under test where feasible; reusing the same algorithm can conceal a shared defect.

## Red, Green, and regression

For a new behavior or known defect, write a focused group of related scenarios and confirm that they expose the missing or incorrect behavior before making the change. Inspect the reason for failure: a failed behavioral assertion provides different evidence from a compilation error, a broken fixture, or environmental failure. Record the distinction when it matters.

Implement the necessary behavior and verify that the targeted scenarios pass. Refactor with assertions and requirement coverage intact, then run appropriate regression checks. Choose smaller cycles for uncertain or difficult-to-isolate changes. A coherent batch may be more efficient than repeating the entire cycle for each assertion.

For a behavior-preserving refactor, start from a passing baseline and check that observable outcomes remain unchanged. Do not introduce an artificial failing test merely to demonstrate Red. For an existing change without pre-implementation evidence, verify the result honestly; do not reconstruct an alleged historical Red.

## Verification boundaries

Choose coverage that matches the failure mode:

- Unit tests for local decisions, pure computations, and boundary values.
- Integration tests for real contracts and effects across components.
- Acceptance tests for agreed user-visible or domain outcomes.
- Manual verification when perceptual quality, interaction, or environmental conditions are not adequately covered by deterministic assertions.

For scenarios involving interacting rules, hypothetical futures, or repeated execution, consider [simulation and forecasting](simulation.md) as complementary evidence.

Preserve meaningful regression coverage instead of optimizing for arbitrary test counts. Reuse trusted evidence where the relevant baseline has not changed; rerun when changed dependencies, risk, or missing evidence warrant it. A passing test run establishes only the behaviors actually exercised.
