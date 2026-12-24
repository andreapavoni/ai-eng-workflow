# AI Engineering Workflow

A tool-independent methodology for effective, incremental, human-supervised software engineering with AI assistance.

The aim is to deliver verifiable software changes with less avoidable context growth, computation, and operational friction, without sacrificing engineering quality.

This is not an autonomous development system, a multi-agent framework, or a monolithic orchestrator. It favors simple, specialized, composable tools and adapts the amount of process to the work.

This repository is developed first for the maintainer's own engineering practice. Wider applicability will be evaluated through actual use rather than assumed in advance.

## Start here

If you have a project idea or want to apply the workflow to existing work, use the [getting started guide and bootstrap prompt](GETTING_STARTED.md).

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

| Checkpoint | Scope |
| --- | --- |
| OPT-05.1 | Methodological foundation |
| OPT-05.2 | Selective extraction and generalization of existing engineering knowledge |
| OPT-05.2.1 | Project bootstrap and specification discovery |
| OPT-05.3 | Knowledge library consolidation |
| OPT-05.4 | Adapters, templates, and diagnostic tools |
| OPT-05.4.1 | Agent Skills composition and integration |
| OPT-05.5 | Validation on a second real project |

The roadmap is provisional and may evolve in response to evidence. Generators, installers, sophisticated configuration, and autonomous orchestration are outside the current scope.

## Contributing

This repository applies its own methodology. Work is organized into reviewable checkpoints, with substantive decisions approved by the maintainer. See [repository instructions](AGENTS.md).
