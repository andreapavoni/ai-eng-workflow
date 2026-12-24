# Core methodology

## Purpose and scope

This methodology defines how humans and AI agents collaborate on software engineering tasks. It is independent of model, platform, programming language, and architecture.

It defines responsibilities and decision boundaries, not a mandatory sequence of ceremonies. The amount of documentation, planning, and verification should match the complexity, uncertainty, consequences, and reversibility of the work.

## Engineering principles

- Separate responsibilities and keep objectives, implementation, and verification distinguishable.
- Prefer the minimum sufficient context, simple tools, and cohesive, verifiable checkpoints.
- Use a single implementing agent by default; delegate selectively and for a stated reason.
- Ground claims in evidence. Preserve uncertainty when evidence is incomplete.
- Escalate in proportion to risk; keep human supervision integral to the process.
- Measure empirically and improve from observed outcomes rather than assumed benefits.

## Responsibilities and decision boundaries

The human owner is accountable for project objectives, constraints, substantive decisions, and acceptance. The agent may propose changes and choose implementation details within the approved boundaries. It may not unilaterally change those boundaries.

Substantive decisions include changes to public behavior or contracts, domain semantics, architecture, security or persistence guarantees, acceptance criteria, or the agreed scope and associated risk. Routine, reversible implementation choices within those boundaries do not require individual approval.

An explicit instruction that already establishes an adequate scope and constraints may serve as approval for the work it authorizes. Do not request approval again merely to satisfy the process. Silence, ambiguous intent, or approval of an assessment alone does not authorize implementation.

If new evidence invalidates an approved assumption or reveals a conflict that requires a substantive decision, stop the affected work, explain the impact and options, and obtain a decision. Continue unaffected work only if it remains within the approved scope.

Record enduring decisions and material constraints in the project-owned artifacts used by subsequent work. A conversation may initiate a decision, but it should not be the only source of information needed to maintain or verify that decision.

## Context management

Acquire context deliberately:

1. Identify the current objective, constraints, acceptance criteria, and authoritative project artifacts.
2. Inspect the relevant baseline and interfaces rather than reading the entire project by default.
3. Select applicable engineering knowledge and expand the context when dependencies, uncertainty, or risk require it.
4. Record the baseline and relevant decisions in a concise handoff or delivery record when they matter to subsequent work.

Minimum sufficient context does not mean minimum tokens at any cost. Do not omit necessary evidence, applicable constraints, or relevant dependencies to reduce usage. Recheck previously read information when the baseline changes or its validity is uncertain.

Project-specific approved requirements govern the task; reusable knowledge informs it. Raise material conflicts or ambiguities rather than silently treating a generic recommendation as a replacement for a project decision.

## Discovery and specification

When the objective, domain, or constraints are not yet clear, use a collaborative, Socratic approach to discovery. Begin with the owner's intent and ask focused questions to uncover important behavior, boundaries, and uncertainty. Challenge assumptions with concrete scenarios and counterexamples; offer meaningful alternatives and their trade-offs without steering the owner toward an unsupported decision.

Prefer one substantive question at a time, or a small group of closely related questions when that reduces friction. Do not turn discovery into a mandatory questionnaire. Clarify domain requirements and constraints before committing to unnecessary technical choices. Domain and technical exploration may inform each other as evidence emerges; distinguish a business requirement from a proposed implementation or architectural decision.

Keep agreed decisions, assumptions, unresolved questions, and acceptance criteria distinguishable. Consolidate outcomes progressively in the project context. Identify which uncertainties actually block the next checkpoint and which can safely remain open. Obtain the owner's decision on substantive issues; do not mistake agreement to explore an option for approval to implement it.

Discovery is part of specification and assessment, not an additional mandatory gate. Stop or narrow the inquiry when sufficient clarity exists for the next coherent checkpoint. Reopen questions when material new evidence or an approved change warrants it.

## Communication

Prefer concise, information-dense communication. Expand when complexity, uncertainty, risk, or the user's needs warrant more detail. Avoid repetition and unnecessary reports without omitting relevant evidence, rationale, decisions, or limitations. Make questions, recommendations, and requests for approval easy to act on.

## Delivery lifecycle

A checkpoint is a cohesive unit of work with a defined outcome, bounded scope, and evidence by which the outcome can be accepted. Large tasks should be divided where the resulting checkpoints remain independently understandable and verifiable.

| Activity | Expected outcome |
| --- | --- |
| Specification | Record the intended outcome, constraints, scope, and acceptance criteria. |
| Assessment | Establish the relevant baseline, dependencies, impact, uncertainties, risks, and a proposed plan; identify decisions that require approval. |
| Approval | Confirm the authorized scope and resolve substantive decisions before implementing the affected work. |
| Implementation | Make the approved changes without unrelated refactoring or scope expansion. |
| Verification | Collect evidence against acceptance criteria, relevant regressions, and identified risks. |
| Delivery | Present a reviewable change, its evidence, limitations, and outstanding decisions for explicit acceptance. |
| Measurement | Capture useful resource, quality, and friction observations where available. |

These activities may be combined for straightforward work or repeated as new evidence emerges. They need not be separate sessions or documents. An assessment is read-only unless investigative changes are specifically authorized.

For a small documentation correction, an explicit request, a targeted inspection, a narrow edit, and a diff check may suffice. A change to a critical behavioral contract may require a separate assessment, explicit approval, regression tests, and an independent review before acceptance.

## Delegation and escalation

Start with one implementing agent. Consider specialist input or independent review when uncertainty, required expertise, cross-component impact, or the consequences of defects justify the additional cost.

State the purpose, scope, expected output, and authority of any delegation. Provide only the context needed for that task. Avoid recursive or speculative delegation.

The implementing agent remains responsible for integrating relevant findings. A reviewer evaluates the change against the approved contract and evidence; it does not silently redefine the intended behavior. Human approval is required for substantive changes revealed by a review.

## Verification and acceptance

Choose verification methods according to the acceptance criteria and failure modes: automated tests, contract checks, static analysis, manual inspection, playtesting, or independent review as appropriate. A passing test run is evidence of what that run covered, not proof of overall correctness.

Report:

- The revision or artifact verified and the methods actually used.
- Observed results, including failures and material findings.
- Checks not performed, their reasons, and remaining uncertainty.

Do not claim success for unexecuted or unavailable checks. For a meaningful defect, reproduce it where feasible, apply a scoped correction, and add or identify regression coverage. Re-review the correction and affected behavior; repeat wider checks when the impact warrants it.

Unmet acceptance criteria and unresolved blocking findings prevent an unconditional acceptance recommendation. Non-blocking findings and residual risks must be disclosed for the owner to assess.

Distinguish implementation completion, successful verification, acceptance, and integration into the target baseline. Deliver through the project's authorized version-control and review process. Report CI results when CI is available and applicable. The human owner explicitly accepts the checkpoint and authorizes integration.

## Empirical measurement

Collect useful observations about resources consumed, correctness and rework, and operational friction. Use existing data wherever practical. Missing telemetry is a limitation, not a reason to block otherwise valid delivery or invent data.

Prefer deterministic collection and conservative attribution when reliable logs are available. Record the measurement scope, units, source, relevant baseline or revision, and known limitations. Preserve distinctions such as cached and non-cached inputs, cumulative usage and peak usage, and implementation and review phases when the data supports them.

Compare similar work where possible. Different scope, complexity, tooling, or measurement methods can make observations non-comparable. Do not infer causation or convert reported usage into monetary costs without sufficient evidence. Correctness of measurement takes precedence over collection performance.

## Methodology evolution

Separate observations and hypotheses from approved methodological rules. A useful local practice is a candidate for generalization, not automatically a universal requirement.

Propose changes with their rationale, applicability, and known trade-offs. Prefer the smallest useful revision, validate it through real work, and revise it when evidence contradicts its assumptions. Avoid adding ceremony or automation solely to enforce the existence of the methodology.
