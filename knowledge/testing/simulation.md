# Simulation and forecasting

## Applicability

Use simulation when meaningful behavior emerges from interacting rules, time, workloads, or repeated decisions and isolated scenarios provide insufficient insight. Forecasting is useful when possible future outcomes must be evaluated under stated assumptions. Neither is required for every application.

## Distinguish the execution modes

- Historical replay reconstructs state from recorded facts under the applicable historical semantics. It is not a new experiment.
- Forecasting explores a possible future from a given baseline and assumptions, such as unchanged conditions or known intentions.
- Simulation explores selected hypothetical states, inputs, decisions, or environments to answer a defined question.

Reuse authoritative domain behavior where appropriate rather than inventing a second rules engine that can drift. If an approximation is used for speed or because data is unavailable, state its assumptions, intended scope, and limitations.

Isolate speculative execution from authoritative state, persistent records, real schedules, and external effects. It may produce hypothetical outcomes and candidate events, but those are not committed facts. If predictions are exposed to users, respect the same information and authority boundaries as the application.

## Reproducible experiments

Start with a specific validation goal or exploratory question. Record the baseline or code revision, initial state, relevant rules and parameters, scenario inputs, time progression, and random seeds or other nondeterministic inputs where relevant. Report enough detail to repeat the run or explain why exact reproduction is unavailable.

Prefer controlled clocks, deterministic inputs, and small observation helpers where they answer the question. Use representative scenarios, boundary cases, and varied inputs as needed; a single seeded run does not establish a general property. Observe the relevant state, effects, invariants, and measures instead of collecting unrelated output.

## Verification and interpretation

Use independent expectations or invariants to validate known behavior. Simulation can reveal unexpected interactions and guide further tests, but exploratory results do not replace approved acceptance criteria or real integration checks.

Verify that the speculative environment cannot mutate authoritative data or trigger real actions. When the domain supports independent time advancement or replay, compare the appropriate outcomes with [temporal modeling](../domain/temporal-modeling.md) and [Event Sourcing](../architecture/event-sourcing.md) guidance.

Keep forecast assumptions, observed outcomes, and hypotheses distinct. Report uncertainty, limitations, and the relevant conditions of the observation rather than claiming that a projected future or sampled result is guaranteed.
