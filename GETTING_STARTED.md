# Getting started

Use AI Engineering Workflow as a reference while developing a project, not as a framework to install. This guide assumes that the assistant can read this repository through a local checkout, a repository URL, or another available file-access mechanism.

## Start with an idea

1. Open a conversation with an assistant that has access to the repository. Provide the bootstrap prompt below and describe the idea in your own words. An informal description is enough to start.
2. Explore the intended outcomes, domain, constraints, and meaningful alternatives together. Use targeted questions, examples, and counterexamples rather than trying to produce exhaustive specifications in one pass.
3. Consolidate agreed requirements, domain concepts, technical decisions, acceptance criteria, and open questions in a project-owned record. A single living document is enough initially. Choose the actual location and level of formality together.
4. Identify the first useful, coherent checkpoint. Select only the engineering knowledge relevant to that work from the [library index](README.md#knowledge-library).
5. Assess the baseline and proposed implementation, resolve substantive decisions, and proceed through the [delivery lifecycle](core/methodology.md#delivery-lifecycle) when the scope is approved.

Discovery may continue between checkpoints. You do not need to resolve the entire future architecture before producing useful software.

## Plan sessions and capabilities

Before the first implementation checkpoint, agree on a simple initial working arrangement using the [session lifecycle](core/methodology.md#session-lifecycle) and [resource allocation](core/methodology.md#resource-allocation) guidance. For a small project, one conversation and one implementing agent may suffice, with the owner reviewing the result. A longer or riskier project may benefit from distinct coordination, design, engineering, review, and exploration contexts.

Decide which responsibilities actually warrant separate sessions, where approved decisions and handoff evidence will live, and which capabilities and deterministic tools are available. Choose initial model configurations appropriate to the work and define when fresh context, independent review, or escalation is useful. Treat this arrangement as a provisional choice; revisit it when evidence shows that quality, resource use, latency, rework, or friction can be improved.

### Illustrative working profile

The following is the maintainer's reported working configuration as of December 2026. It is an example of current practice, not a normative rule, comparative benchmark, or claim that these models are optimal. Model names, reasoning modes, and platform settings may change; substitute available capabilities as appropriate.

| Responsibility | Example configuration |
| --- | --- |
| Coordination, interpretation of results, and routine tasks | ChatGPT, GPT-6.2 Sol Instant |
| Product and interaction design, specifications, and methodological discussion | ChatGPT, GPT-6.2 Sol Medium |
| Assessment and implementation of coherent checkpoints | Codex, GPT-6.2 Sol Medium, Standard speed; one implementing agent by default |
| Independent review of high-risk contracts or changes | ChatGPT, GPT-6.2 Sol High |
| Collection and analysis of usage metrics | Local deterministic scripts |
| Substantive decisions, playtesting, and acceptance | Human owner; also handles push, CI monitoring, and merge when convenient |

Select or adjust this profile according to the actual project and tools. Do not allocate a separate session to every row by default.

When a recurring activity benefits from reusable operational instructions, use the [Agent Skills adapter](adapters/agent-skills/README.md) to propose a project-specific skill. No skill is required just to begin work.

## Bootstrap prompt

Copy and adapt the following prompt. Supply the reference repository location and optionally an existing project location. Leave questions about the product or technology open if you have not decided them.

```text
Help me develop a software project using AI Engineering Workflow.

Methodology repository: [local path or accessible repository URL]
Existing project, if any: [path or URL]
Initial idea or objective: [describe it in your own words]

Read README.md and core/methodology.md from the methodology repository.
Use core/knowledge-policy.md and the knowledge index to select relevant
engineering guidance as needed. Do not load every knowledge unit.
If a referenced artifact is unavailable, state the limitation.

Start with a focused Socratic discovery of the idea, or assess the relevant
existing project context if the project is already underway.
Ask meaningful questions, challenge assumptions, and explain genuine
alternatives and trade-offs. Distinguish domain requirements from technical
decisions. Do not assume a particular architecture or technology stack.

Keep responses concise and information-dense unless more detail is needed.
Distinguish verified facts, assumptions, recommendations, and my decisions.
Consolidate approved decisions in the project's own documentation rather than
relying on conversation history. Propose a minimal documentation structure,
but do not create or change files without the appropriate authorization.

Propose a proportionate working arrangement: responsibilities that benefit
from dedicated sessions, when to reuse or replace session context, focused
handoffs, initial model and reasoning allocation, independent review,
available deterministic tools, and how to measure and improve the workflow.
Do not impose a fixed session topology or escalate capacity without a reason.
If a recurring task warrants a skill, propose its composition using
adapters/agent-skills/README.md; do not create or install skills by default.

When there is enough clarity for the first useful checkpoint, propose its
scope, acceptance criteria, and assessment plan. Discuss substantive
decisions and obtain approval before implementing the affected work.
```

## Continue or resume existing work

For an existing project, provide its location, the immediate objective, and any relevant project records. Reuse its approved requirements, architecture and conventions. Inspect the current baseline before proposing changes; do not restart discovery or replace existing decisions unless new evidence warrants it.

Reuse a relevant session or resume with a concise handoff following the [session lifecycle](core/methodology.md#session-lifecycle). Persist information that will matter in later sessions in the project itself.

## Keep the two repositories distinct

The methodology repository supplies process guidance and reusable engineering knowledge. The consuming project owns its own specifications, decisions, code, tests, and operational instructions. [AGENTS.md](AGENTS.md) governs work on the methodology repository itself; it is not a ready-made instruction file for every consuming project.

There is no need to copy the entire knowledge library or create a standard directory tree in the consuming project. Reference the methodology repository at a known revision when reproducibility matters and retrieve only what is needed. The project may adopt a different workflow where its approved constraints require it.

For a new project, discovery and the initial project record are sufficient starting points. Add infrastructure, automation, and tool-specific integration only when justified by the work.
