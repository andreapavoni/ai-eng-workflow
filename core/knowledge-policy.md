# Knowledge policy

## Responsibility and boundaries

The knowledge library contains reusable engineering expertise: concepts, techniques, trade-offs, practical guidance, and verification considerations. It complements the [core methodology](methodology.md), which governs the delivery process.

Project context owns local requirements, decisions, conventions, and invariants. Knowledge may inform those decisions but cannot override them. Tool-specific loading, installation, or execution instructions belong to adapters, not to the knowledge itself.

## Organization and composition

Introduce knowledge units when real work demonstrates a need. Candidate areas include domain-driven design, CQRS, event sourcing, Rust, React, frontend and backend engineering, testing, and API design.

Each unit should have a coherent responsibility and be useful when loaded selectively. Make its applicability, assumptions, important recommendations, limitations, and relevant dependencies clear. Reference related units instead of duplicating their contents.

Do not prescribe a rigid file format, dependency system, or taxonomy before the library contains enough actual material to justify one.

## Consumption

A project selects relevant knowledge according to its technology, architecture, risk, and current task. An agent should load the necessary units, not the entire library by default.

When guidance conflicts, inspect the applicability and assumptions of each source. Preserve approved project requirements and escalate substantive conflicts rather than inventing a resolution or silently changing the project.

## Contribution and evolution

Project experience can produce candidates for reusable knowledge. Before incorporation:

1. Identify the problem, observed behavior, and underlying engineering principle.
2. Separate the general lesson from project-specific assumptions, identifiers, and implementation choices.
3. Describe where the guidance applies, where it may fail, and what evidence supports it.
4. Check for overlap or conflict with existing knowledge and obtain review through the normal delivery lifecycle.

Preserve useful provenance, subject to permission to share the source. Never copy sensitive or unauthorized project material into the library.

Distinguish validated guidance from tentative recommendations. Prefer consolidation or correction of existing knowledge over accumulating redundant units. Reassess guidance when contrary evidence or material changes in the relevant technologies arise.
