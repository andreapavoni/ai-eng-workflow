# Minimal onboarding and checkpoint record

This optional example supplements the [adoption contract](../GETTING_STARTED.md#adoption-contract). Adapt or reuse existing project-owned artifacts instead of copying this file by default. Omit inapplicable fields and mark material unknowns; do not invent evidence or approval. No fixed name, layout or separate record is required.

## Reusable record

- **Purpose and immediate objective:**
- **Constraints and open questions:**
- **Methodology:** accessible reference, revision or stated uncertainty, access method.
- **Target and authority:** project location/ref, read/write/execute scope, owner or other authorized decision maker.
- **Baseline:** revision or no baseline, working-state limitations, accepted/observed/disputed/unknown behavior, relevant evidence and verification limitations.
- **Existing conventions and artifacts:** effective instructions, relevant skills, decisions and evidence locations, verification commands; reuse/reference/additive proposal/conflict/leave untouched.
- **Proposed checkpoint:** outcome, scope and exclusions, acceptance criteria, assessment and verification approach.
- **Owner disposition:** approved scope or pending decision, authorized changes, relevant stop condition.
- **Delivery / handoff:** actual revision and material working-state differences, changed or reused artifacts, evidence and results, unverified items, findings (blocking or non-blocking), next step. Confirm the receiving session can access the references.

## Worked example — brownfield adoption and handoff

The following example is fictional. It demonstrates a no-new-file adoption and focused handoff, not an actual validation run.

- **Purpose and objective:** a small local task tracker; improve a filtered list without changing task storage.
- **Constraints:** keep existing CLI behavior and persistence format; no dependencies or global configuration changes. Whether archived tasks belong in the default view is unresolved.
- **Methodology:** owner-provided local checkout at an explicitly supplied revision; read access only.
- **Target and authority:** local task-tracker checkout at the owner-supplied revision; read-only preflight authorized. Owner controls scope, writes and acceptance.
- **Baseline:** relevant tracked files match the stated revision; an unrelated untracked notes file is present and must remain untouched. Existing README documents the CLI; owner confirms list ordering with a previously accepted test result for that revision. Archive filtering is observed but not accepted; default-filter semantics are disputed; storage compatibility is to be checked. Prior test evidence does not establish a new run.
- **Artifacts:** existing root instructions and nested test instructions apply; reuse as-is. Reuse README and existing decision log. Existing test command is identified, not executed. No new skill or record file is needed.
- **Proposed checkpoint:** clarify archived-task behavior, then implement the approved filter only. Preserve ordering, CLI contract and persisted data. Verify targeted existing checks and new regression tests if warranted; use a disposable data fixture.
- **Owner disposition:** adoption without writes approved in this illustrative scenario. Filter implementation and test execution remain pending explicit scope approval; do not change files.
- **Handoff:** use the named revision and existing documentation; inspect applicable instructions and confirm access. No files changed and no new tests run. The unresolved filter decision blocks implementation; storage compatibility remains unverified. Next step: obtain the owner's filter decision and authorize the checkpoint. Stop before implementation if that decision or required access is missing.

A new idea can use the same record with no baseline, no project location yet and discovery as the next step. A project with equivalent instructions may reuse them without modification even after implementation is authorized. The record should grow only as useful evidence becomes available.
