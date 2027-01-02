---
name: workflow-diagnostics
description: Collect, record, and interpret workflow measurement evidence for explicit diagnostic requests, checkpoint measurement, or an authorized periodic review. Use to assess resource consumption, verification quality, rework, and model allocation without changing project code or configuration.
---

# Workflow diagnostics

## Establish scope

- Determine the requested mode: on-demand assessment, checkpoint capture (before, after, or both), or periodic review explicitly authorized by the owner. Do not schedule work, start a persistent agent, or collect unrelated data.
- Identify the accessible measurement sources, requested time window, project/checkpoint context, and available delivery or acceptance evidence. Prefer an existing source and deterministic commands; do not install tools or reconstruct missing usage.
- Read [measurement records](references/measurement-records.md) when capturing or reviewing history. Read [ccusage](references/ccusage.md) only when that source is relevant. Use the methodology's resource allocation, verification and empirical measurement guidance when accessible.
- A project label supplied for context is not evidence that aggregate usage belongs to that project. Establish actual attribution separately: use an explicitly identified session or report scope when available, not an inferred Git commit, working directory or project label. If identity, coverage or a necessary baseline is unavailable, state the limitation and do not silently substitute an aggregate.

## Collect and preserve evidence

1. Obtain the smallest useful report from an available tool or user-provided data. Record source, version if known, filters, time basis, measurement scope, and actual metric semantics. Use deterministic parsing and arithmetic locally where available; capture exit status and sanitized warnings, and distinguish usable partial observations from incomplete or ambiguous attribution. Pass only compact authorized metrics to the assistant; do not estimate missing values.
2. For a before/after comparison, record the initial snapshot before work starts and the final snapshot after it ends. Compare only compatible snapshots. If other activity, delayed logging, changed filters or configuration, or a reset may affect the delta, disclose that limitation; do not claim isolated checkpoint attribution.
3. Link resource observations with available test results, owner validation, review findings, rework, latency, or other relevant evidence. Distinguish observed outcomes from reported outcomes and unknowns. Keep implementation, review and diagnostic overhead separate when the evidence permits.
4. If the owner has authorized persistence and supplied an accessible local history location, append records using the format in [measurement records](references/measurement-records.md). Otherwise report the observations without writing; ask for a location only if persistence is requested. Never write into a project checkout by default, change source logs, upload telemetry, or commit private data.

## Interpret and report

- Review only the relevant history and its referenced records and correction lineage. Exclude superseded records and deltas invalidated by corrected snapshots; stop affected comparisons if history integrity or compatibility cannot be established. Avoid repeated analysis of overlapping totals or unrelated sessions. Compare equivalent work where possible. Consider quality, risk, scope, latency, rework and human effort alongside resource measurements.
- Identify any unusual consumption or friction and plausible explanations. Distinguish facts, owner-reported observations, hypotheses and recommendations. Do not infer causation from a token delta or convert usage into subscription credits or actual monetary cost.
- Recommend the least demanding model and verification approach that can reliably perform a task; explain why an escalation or a lighter configuration may help. Do not omit necessary verification, assume stronger models are always better, or automatically change model settings, workflows or project decisions.
- Return a concise report: scope/source and limitations; relevant metrics and comparisons; verification and delivery evidence; observations; hypotheses and confidence; recommendations and decisions requiring owner approval. State whether records were appended, and which expected measurements were unavailable.

## Boundaries

Read-only with respect to the consuming project, logs and tool configuration. The only routine write is an authorized append to the local diagnostic history. No automatic delegation, external transmission, tool installation, scheduler setup or project change. Use a lightweight agent configuration by default; escalate only with a reason. Do not activate for ordinary implementation, review, debugging, or a general question that does not request workflow diagnostics.
