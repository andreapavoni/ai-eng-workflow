---
name: compose-project-skill
description: Compose or revise a project-owned engineering skill for a recurring workflow, using approved project context and AI Engineering Workflow guidance. Use for explicit skill creation or adaptation requests.
---

# Compose a project skill

## Establish the need

1. Identify a concrete recurring task, its expected outcome, a representative request, and the intended project and agent environment. If the task is one-off, prefer a task prompt; for durable repository conventions, prefer the project's instruction file.
2. Inspect relevant project instructions, approved decisions, and existing skills. Reuse or improve an existing skill when appropriate; do not introduce a new skill solely because a technology or engineering discipline is present.
3. Locate the AI Engineering Workflow repository using the location and revision supplied by the user or recorded in the project context. Read its `README.md`, `core/methodology.md`, and `core/knowledge-policy.md`. Retrieve only knowledge units needed for this workflow. If a necessary source is inaccessible, identify the gap and ask for access or an approved alternative; do not invent its guidance.

## Propose the composition

- Define a single coherent responsibility, a specific trigger, representative non-trigger cases, and the expected evidence or output.
- Select the relevant knowledge units and identify the local contracts, conventions, verification commands, and decision boundaries the skill needs. Distinguish shared guidance from project-specific requirements.
- Identify the intended skill directory and any existing name, scope, or instruction conflicts. Preserve approved project decisions and resolve substantive conflicts with the owner.
- Propose the smallest useful change and its dependencies. Obtain approval for substantive decisions and for writes not already authorized by the request. Do not install or activate skills elsewhere, create agents, or add tools or dependencies without authorization.

## Author the skill

Write an Agent Skills folder with a concise `SKILL.md`. Use a lowercase hyphenated `name` matching the directory and a short `description` that identifies the workflow and when it is relevant. Keep operational steps, contextual lookups, boundaries, and expected verification clear.

Reference authoritative project and methodology artifacts rather than reproducing their contents. Record a resolvable methodology location and revision when reproducibility matters; do not assume a particular local absolute path or network access. Use relative paths for bundled references. If the target environment cannot access external sources, propose bundling only the necessary authorized material, with its source and revision. Avoid deeply nested references, circular loading, and reading the entire library.

Add scripts or supporting resources only when a repeatable need justifies them. Use the platform's native skill authoring or validation facilities where appropriate; no proprietary generator is required.

## Verify and hand off

- Check the format, name, trigger, required references, and intended scope in the target environment. Use a standard or native validator when available.
- Inspect at least one representative triggering case and one unrelated case that should not activate the skill. Check for redundant context, contradictory guidance, unintended permissions, and behavior when a required source is missing.
- Exercise the skill on a representative task when authorized and proportionate; distinguish editorial checks from actual execution and report outstanding validation.
- Return the change, rationale, source references, verification evidence and limitations for owner review. Propose any subsequent changes through the normal delivery lifecycle. Do not treat creation or successful validation as permission to use a skill beyond its approved scope.
