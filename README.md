# AI Engineering Workflow

A tool-independent methodology for effective, incremental, human-supervised software engineering with AI assistance.

Use it to turn ideas into verifiable software changes, preserve accepted behavior, and reduce unnecessary context growth, computation, and rework without sacrificing engineering quality. It works with new and existing projects, regardless of technology stack.

This is not an autonomous development system, a multi-agent framework, or a monolithic orchestrator. It favors simple, specialized, composable tools and adapts the amount of process to the work.

This repository is developed first for the maintainer's own engineering practice. Wider applicability will be evaluated through actual use rather than assumed in advance.

## Start here

1. Give your AI assistant access to this repository through its GitHub URL or a local checkout.
2. Open a conversation and copy the [bootstrap prompt](GETTING_STARTED.md#bootstrap-prompt).
3. Describe your project idea or your existing project's immediate objective in your own words.

No installation, project migration, or tool-specific setup is required. The assistant helps you choose the next useful step, and you remain in control of decisions and acceptance. See the [getting started guide](GETTING_STARTED.md) for access options and examples.

Start with the smallest workflow that works for your project. Introduce additional structure only when it solves a real problem.

## How the workflow works

Work in small, cohesive checkpoints with an explicit outcome and acceptance criteria:

1. **Specification:** define the desired outcome and constraints.
2. **Assessment:** understand the baseline, impact, and risks; propose a plan.
3. **Approval:** agree on scope and substantive decisions.
4. **Implementation:** deliver the approved changes without unrelated work.
5. **Verification:** gather evidence of correctness and preservation of accepted behavior.
6. **Delivery:** present the result for explicit human acceptance.
7. **Measurement:** use available evidence to improve quality and resource use.

These activities can be combined or repeated; they do not require seven separate documents or sessions. Start with one agent and add independent review, dedicated sessions, or specialized knowledge when justified. See the [core methodology](core/methodology.md#delivery-lifecycle) for details.

## Organization

- **Core methodology:** how work is specified, assessed, approved, implemented, verified, delivered, and measured. Start with [the methodology](core/methodology.md).
- **Knowledge library:** reusable engineering expertise, selected according to the task. Its organization and evolution follow the [knowledge policy](core/knowledge-policy.md).
- **Project context:** project-owned objectives, architecture, constraints, decisions, and selected knowledge. It is not part of the universal methodology.

Tool-specific adapters may connect these layers to particular platforms. Neither the core nor the knowledge library should depend on those adapters.

The knowledge library is available below. The [Agent Skills adapter](adapters/agent-skills/README.md) provides a way to compose project-specific workflows using the existing knowledge. Other adapters will be introduced separately when needed.

## Knowledge library

- Architecture: [modular and hexagonal design](knowledge/architecture/modular-design.md), [CQRS](knowledge/architecture/cqrs.md), [Event Sourcing](knowledge/architecture/event-sourcing.md)
- Backend: [transactional consistency](knowledge/backend/transactional-consistency.md), [API design](knowledge/backend/api-design.md)
- Domain: [domain modeling](knowledge/domain/domain-modeling.md), [temporal modeling](knowledge/domain/temporal-modeling.md)
- Frontend: [client architecture](knowledge/frontend/client-architecture.md)
- Rust: [engineering and code quality](knowledge/rust/code-quality.md)
- Testing: [behavior-driven testing](knowledge/testing/behavior-driven-testing.md), [simulation and forecasting](knowledge/testing/simulation.md)

These units provide engineering guidance, not universal requirements. Select the applicable units and evaluate their assumptions against project context. Their cross-project portability remains subject to further validation.

## Roadmap

This is the development roadmap for AI Engineering Workflow itself, not a checklist for projects using it.

| Checkpoint | Scope |
| --- | --- |
| OPT-05.1 | Methodological foundation |
| OPT-05.2 | Selective extraction and generalization of existing engineering knowledge |
| OPT-05.2.1 | Project bootstrap and specification discovery |
| OPT-05.3 | Knowledge library consolidation |
| OPT-05.4 | Adapters, templates, and diagnostic tools |
| OPT-05.4.1 | Agent Skills composition and integration |
| OPT-05.4.2 | Workflow diagnostics and local measurement history |
| OPT-05.5 | Validation on a second real project |

The roadmap is provisional and may evolve in response to evidence. Generators, installers, sophisticated configuration, and autonomous orchestration are outside the current scope.

## Contributing

This repository applies its own methodology. Work is organized into reviewable checkpoints, with substantive decisions approved by the maintainer. See [repository instructions](AGENTS.md).
