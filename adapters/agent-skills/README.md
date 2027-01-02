# Agent Skills adapter

Use the [Agent Skills standard](https://agentskills.io/specification) to turn selected engineering knowledge and project context into practical, reusable workflows. This adapter does not replace the core methodology or make every knowledge unit a skill.

## Choose the smallest useful artifact

| Need | Prefer |
| --- | --- |
| A one-off objective or constraint | Task prompt |
| Persistent project or directory conventions | Project instructions (for example, AGENTS.md) |
| Engineering concepts, trade-offs, or reference guidance | Knowledge unit |
| A recurring task that benefits from operational instructions | Skill |

Do not create a skill for each language, framework, or role by default. A single skill can refer to several knowledge units while remaining focused on one workflow; an agent can use multiple relevant skills without delegating the work.

## Available skills

- [compose-project-skill](compose-project-skill/SKILL.md) — create or refine project-owned skills when repeated work justifies them.
- [workflow-diagnostics](workflow-diagnostics/SKILL.md) — collect and interpret workflow evidence, optionally appending a private local measurement history. Use it on demand, around a checkpoint, or for an authorized periodic review. No installation, persistent agent or scheduler is required.

To try workflow diagnostics, reference its `SKILL.md` and preserve its bundled `references/` when copying it into an approved skill location. For example:

```text
Use workflow-diagnostics from AI Engineering Workflow.
Capture the current local Codex usage before my next checkpoint using
ccusage if available. Use my authorized local measurement history at
[accessible path], and report the scope and limitations.
```

After the checkpoint, request a second capture and comparison against the recorded baseline. For a read-only trial omit persistence; the agent reports instead. A periodic review is a separate invocation, not a schedule created by the skill.

## Optional structural retrieval

Use [indxr](../indxr.md) when targeted symbol or dependency navigation benefits from a structural index. It is an optional tool reference, not a skill or a dependency of workflow-diagnostics. Keep authoritative source reads and native search available; no automatic installation or configuration is required.

## Compose a project skill

Use [compose-project-skill](compose-project-skill/SKILL.md) when real work reveals a recurring activity that warrants a reusable skill, or an existing skill needs refinement. Start by providing the project location, the methodology location and revision if known, and a description of the task. For example:

```text
Use compose-project-skill from AI Engineering Workflow.
Inspect the relevant project instructions and existing skills.
We repeatedly review changes to domain contracts and their invariants.
Propose a focused project-owned review skill using the relevant knowledge,
project decisions, and existing verification commands. Do not change files
until the proposed scope and any material decisions are approved.
```

Such a skill might use domain modeling and transactional consistency guidance, adding Rust or Event Sourcing guidance only if the task requires it. A single documentation correction would normally not justify a new skill.

## Use with Codex or another compatible agent

If the agent can read this checkout or repository, reference `adapters/agent-skills/compose-project-skill/SKILL.md` directly from the methodology repository root for a single composition task.

For recurring use in Codex, with the owner's approval, place a copy of the `compose-project-skill` directory in the consuming repository's `.agents/skills/` directory. Inspect existing names first; do not overwrite a project skill implicitly. The source copy in this adapter directory is not automatically registered in a consuming project.

The resulting project skill can use the same standard format and target its approved project-specific location. Codex's built-in `$skill-creator` can assist with authoring; it is optional. For other environments, use their documented loading mechanism or explicitly provide the skill instructions. See the [official skill documentation](https://learn.chatgpt.com/docs/build-skills).

Keep the source methodology accessible from the consuming project. Supply a local checkout location or accessible repository reference in the project context or invocation; identify the source revision where reproducibility matters. Relative links work for bundled material, but a skill copied into another project cannot assume that paths outside its own folder still resolve. If needed, authorize and bundle only the relevant references rather than copying the whole library.

## Validate and evolve

Review the proposed skill before adoption. Check the [standard's](https://agentskills.io/specification#validation) format and name requirements, for example using `skills-ref validate` when available. Format validation is not behavioral validation: check relevant and irrelevant triggering cases, reference availability, scope, and evidence from representative real use.

As the workflow evolves, amend or remove obsolete skills rather than accumulating overlapping instructions. A new source of knowledge can be contributed to the library under the [knowledge policy](../../core/knowledge-policy.md) when it is genuinely reusable. Project-specific details remain in the project.

This adapter contains instructions only. No generator, installer, additional agent, or tool configuration is required.
