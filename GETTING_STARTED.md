# Getting started

Use AI Engineering Workflow as a reference while developing a new or existing project, not as a framework to install. You can start with one conversation and an idea or objective. The assistant helps you decide what else is useful.

## Provide access to the methodology

Use the repository URL, if your assistant can read it:

```text
https://github.com/andreapavoni/ai-eng-workflow
```

Alternatively, download or clone the repository once, outside your consuming project:

```sh
git clone https://github.com/andreapavoni/ai-eng-workflow.git
```

For local development, a single checkout alongside your projects is a convenient default, for example:

```text
workspace/
├── ai-eng-workflow/
└── projects/
    └── my-project/
```

This layout is illustrative, not required. Give each participating session a locator it can actually read: a local checkout path, accessible repository URL, or other authorized reference. A local path that works in one environment need not work in another. Record the reference and revision in project-owned instructions or a handoff when useful; avoid hard-coding personal machine paths in shared project files. If access is missing, identify the unavailable material and request an accessible reference. Do not duplicate the library, add a submodule, or embed the methodology in every project by default.

## Bootstrap prompt

Copy and adapt the following prompt for a new or existing project. Supply the methodology and project locators that are accessible to the assistant. Set independent language preferences; the example defaults reflect the maintainer's own workflow. Leave undecided product or technology questions open. For a new project, leave the existing-project field empty. For existing work, provide its location and the next objective; a relevant handoff is useful but not required.

```text
Help me develop a software project using AI Engineering Workflow.

Methodology repository: [local path or accessible repository URL]
Existing project, if any: [path or URL]
Initial idea or objective: [describe it in your own words]
Conversation language: [Italian or your preferred language]
Engineering artifact language: [English or your project convention]

Read README.md, core/methodology.md, and the Adoption contract in
GETTING_STARTED.md from the methodology repository. For existing work,
use the read-only inventory and baseline guidance in that guide.
Use core/knowledge-policy.md and the knowledge index to select relevant
engineering guidance as needed. Do not load every knowledge unit.
If a referenced artifact is unavailable, state the limitation.

Act as my human-supervised project coordinator (Orchestrator) by default.
Help me maintain the roadmap, assess results, decide the next checkpoint,
and prepare focused prompts for other sessions when justified. Do not
assume access to those sessions or delegate automatically.

For a new project, start with focused Socratic discovery. For an existing
project, start with a read-only assessment of the relevant baseline,
instructions, accepted decisions, current work, and outstanding checks.
Preserve accepted behavior and project conventions; propose incremental adoption
around the next useful checkpoint rather than restarting discovery.
Ask meaningful questions, challenge assumptions, and explain genuine
alternatives and trade-offs. Distinguish domain requirements from technical
decisions. Do not assume a particular architecture or technology stack.

Use the conversation language for our discussion and the engineering
artifact language for specifications, technical documents, decision records,
skills, handoffs, and prompts for other sessions. Carry both preferences
into handoffs. Respect existing project conventions; do not translate
existing artifacts or product-facing content without approval.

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

## Adoption contract

Choose the starting condition: a new idea, an existing project without this workflow, or an existing project with comparable practices. All three use the same minimal read-only preflight, proposal, authorization and result. This is a decision aid, not a mandatory document or series of ceremonies.

1. **Preflight:** establish the accessible methodology reference/revision, target and authorized scope. For an existing target, inspect the relevant baseline, effective instructions and existing artifacts as described below. An idea without a repository is a valid starting point.
2. **Propose:** identify which existing artifacts satisfy the needed responsibilities, what is missing, any conflicts or uncertainty, and the next useful checkpoint. State proposed writes separately from assessment and discovery. Keep the plan small.
3. **Authorize:** resolve material decisions, agree scope and acceptance criteria, and obtain approval for the affected writes or execution. An existing explicit authorization is sufficient within its scope. If authorization or access is missing, report the limitation and stop the affected work.
4. **Report:** record actual changes (or no change), relevant verification and limitations, unresolved decisions and the next step. Do not equate adoption or documentation creation with approval of the first implementation.

Use the [minimal project and checkpoint record](examples/onboarding.md) if useful. It covers purpose, immediate objective, constraints, open questions, methodology reference/revision and access, target authority, baseline, existing conventions, location of decisions and evidence, proposed checkpoint, acceptance criteria, verification and owner disposition. Reuse existing records or consolidate in a single living document; a conversation-only plan is enough before a project exists. No fixed directory, new skill, or file creation is required.

## Start with an idea

1. Open a conversation with an assistant that has access to the repository. Provide the [bootstrap prompt](#bootstrap-prompt) above and describe the idea in your own words. An informal description is enough to start.
2. Explore the intended outcomes, domain, constraints, and meaningful alternatives together. Use targeted questions, examples, and counterexamples rather than trying to produce exhaustive specifications in one pass.
3. Consolidate agreed requirements, domain concepts, technical decisions, acceptance criteria, and open questions in a project-owned record. A single living document is enough initially. Choose the actual location and level of formality together.
4. Identify the first useful, coherent checkpoint. Select only the engineering knowledge relevant to that work from the [library index](README.md#knowledge-library).
5. Assess the baseline and proposed implementation, resolve substantive decisions, and proceed through the [delivery lifecycle](core/methodology.md#delivery-lifecycle) when the scope is approved.

Discovery may continue between checkpoints. You do not need to resolve the entire future architecture before producing useful software.

## Continue or resume existing work

Use the same bootstrap prompt for an existing project. Provide its location, immediate objective, and any relevant handoff. Inspect the current revision, relevant project instructions and skills, approved specifications and architecture, acceptance evidence, and outstanding work or risks. Avoid an exhaustive audit unless needed. If a conversation predates adoption of this workflow, establish continuity from the project records rather than assuming a fresh baseline.

Propose where the existing workflow already fits and what minimal changes would help. Preserve approved requirements, conventions, and validated behavior. Raise contradictions or missing evidence; do not rewrite documentation, replace project-owned skills, refactor architecture, or restart discovery merely to conform to this repository. Adopt the methodology incrementally from the next useful checkpoint. No migration of existing files is required.

Reuse a relevant session or resume with a concise handoff following the [session lifecycle](core/methodology.md#session-lifecycle). Persist information that will matter in later sessions in the project itself.

### Read-only inventory and baseline

Identify the accessible project root or repository/ref, worktree where applicable, current revision, relevant modified/untracked state and outstanding work. Do not infer a local clean worktree from a remote branch, or execute unreviewed scripts just because they exist. Record unavailable checks as unknown.

Inspect the actual host's effective instruction chain, including applicable directory-scoped instructions, skills and relevant configuration. Identify the scope, provenance, authority and content status of relevant artifacts, including existing specifications, decisions, test and CI commands. Do not follow symlinks outside the authorized target. An artifact's existence does not establish approval or authority to act.

Classify relevant baseline behavior as:

- **Accepted:** supported by an applicable approval and evidence.
- **Observed, not accepted:** present behavior without established acceptance.
- **Disputed:** conflicting requirements, evidence or reported defects.
- **Unknown:** behavior or guarantees not established.

Record the revision, material working-state differences, environment, verification method/result and applicability of evidence. Do not canonize existing defects or infer consent to change unknown behavior. Distinguish pre-existing failures from regressions; characterize or compare relevant behavior before and after where needed. An unresolved critical guarantee blocks unconditional acceptance; resolve it or obtain an explicit revised scope or limitation from the authorized owner. Do not require exhaustive baseline testing.

### Adopt without disrupting existing work

For each relevant artifact select reuse, reference, propose an additive change, conflict pending owner decision, or intentionally leave untouched. Apply actual host instruction precedence and respect approved project conventions. If existing practices already satisfy the responsibilities, adopt them as-is: zero new files is a valid outcome.

For conflicting skill names, nested instruction scopes, unresolved policy conflicts, dirty worktrees or ambiguous target roots, explain the impact and agree the disposition before affected writes. Do not automatically merge or replace instructions, register skills, migrate architecture, stash, revert, commit or overwrite existing work. Recheck the target before applying approved changes; if its state has changed materially, pause and reassess. A separately approved clean or dedicated working context may be preferable. Report what actually changed and what was preserved.

## Plan sessions and capabilities

By default, the bootstrap conversation acts as your coordinating assistant (Orchestrator) when coordination is needed. It can help with discovery directly, propose the next checkpoint, and prepare prompts for other sessions without assuming direct access to them. Before the first implementation checkpoint, agree on a simple initial working arrangement using the [session lifecycle](core/methodology.md#session-lifecycle) and [resource allocation](core/methodology.md#resource-allocation) guidance. For a small project, one conversation and one implementing agent may suffice, with the owner reviewing the result. A longer or riskier project may benefit from distinct coordination, design, engineering, review, and exploration contexts.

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

## Keep the two repositories distinct

The methodology repository supplies process guidance and reusable engineering knowledge. The consuming project owns its own specifications, decisions, code, tests, and operational instructions. [AGENTS.md](AGENTS.md) governs work on the methodology repository itself; it is not a ready-made instruction file for every consuming project.

Project-owned skills may reference the shared library or bundle selected authorized references when necessary for portability, as described in the [Agent Skills adapter](adapters/agent-skills/README.md). Retrieve only relevant knowledge. The project may adopt a different workflow where its approved constraints require it.

For a new project, discovery and the initial project record are sufficient starting points. Add infrastructure, automation, and tool-specific integration only when justified by the work.

## Optional integrations

When a recurring activity benefits from reusable operational instructions, use the [Agent Skills adapter](adapters/agent-skills/README.md) to propose a project-specific skill. No skill is required just to begin work.
