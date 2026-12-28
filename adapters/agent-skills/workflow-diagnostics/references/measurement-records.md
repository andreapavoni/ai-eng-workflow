# Local measurement records

A small, provider-independent JSON Lines history is sufficient for initial use. This is a private diagnostic artifact, not project documentation, a billing ledger or a benchmark database. No storage service, validator, integration script or mandatory installation is required.

## Storage and permissions

Use an owner-selected, authorized local file (for example, `~/workflow-diagnostics/measurements.jsonl`) outside project and methodology checkouts. This path is illustrative, not a required convention. A single history can cover several projects using optional project labels; separate files are also valid. A different session may not have access to the same local file.

Only append when persistence and the location are authorized. Do not persist raw session logs, prompt or response contents, secrets, account identifiers, or unnecessary personal information. Do not upload or commit the history. Use one writer at a time; if safe append is unavailable, access fails, or existing data appears damaged, stop writing and report the issue. Do not overwrite or silently repair previous records.

## Record format (version 1)

Use one UTF-8 JSON object per line. Record only available information; omit optional unknown values rather than using zero. Zero means an observed zero. Use actual non-negative integer token counts; use ISO 8601 timestamps with timezone information. Keep optional labels free-form rather than introducing a taxonomy.

| Field | Meaning |
| --- | --- |
| `version` | Required format version, currently `1`. |
| `id` | Required unique local record ID, generated once and reused on retry. |
| `kind` | Required: `snapshot`, `delta`, or `outcome`. |
| `recorded_at` | Required time the observation was captured. |
| `source` | Required object: `name`, optional `version`, and `details` describing the report or evidence, including relevant effective filters, date/time basis and token definitions when known. |
| `scope` | Required object: `coverage` (e.g. machine, provider, session or checkpoint), `selector` describing actual selection, and optional `window_start` / `window_end` for the measurement scope, not the capture time; describe the report's boundary semantics in `source.details`. |
| `project`, `checkpoint`, `activity` | Optional contextual labels. They do not prove usage attribution. |
| `model`, `reasoning` | Optional observed or explicitly reported configuration labels. Do not infer the configuration of all usage from the current session. |
| `metrics` | Optional object containing source-supported token metrics: `total_tokens`, `input_tokens`, `cache_read_tokens`, `cache_creation_tokens`, `uncached_input_tokens`, `output_tokens`, `reasoning_output_tokens`. |
| `baseline_id`, `final_id` | Required for a delta: IDs of the two preserved snapshots. Optional for an outcome when linking to the measurement. |
| `outcome` | Optional object for an outcome record: status, evidence, and qualitative notes on verification, latency, rework or friction; include whether the evidence is observed or owner-reported. |
| `supersedes_id` | Optional ID of an earlier record corrected by this record; explain the correction in `limitations`. |
| `limitations` | Required array of known caveats; empty only when none are identified. |

A snapshot has at least one numeric metric; an outcome has no usage totals unless recorded separately as a snapshot or delta. A delta has one or more defensibly comparable metrics and links to both snapshots. Record useful partial observations; missing measurements or evidence do not block delivery.

Keep source semantics intact. Some sources include cached input in input totals; others report it separately. Reasoning output may already be included in output. Never sum fields to fabricate a total or subtract cached tokens without verifying the source definitions. Do not normalize unknown semantics by guessing. Retain the source-reported total and documented semantics; compare a metric across sources only when its definition and scope match.

## Before/after and historical analysis

- Capture the same report, source version, effective filters, data selection and time basis before and after the task. Avoid changing the reporting window, including accidentally crossing a relative date boundary. Preserve both snapshots even if no delta is defensible.
- Use deterministic subtraction of matched metric values. Reject negative or incompatible deltas instead of treating them as zero; inspect changed source data or resets. Disclose delayed logs, concurrent work, broader-than-task scope, or any inability to isolate measurement overhead. A valid aggregate delta is not necessarily a checkpoint total.
- Before append, check that the record ID is not already present. On retry reuse the same ID; a conflicting record with the same ID is an error. For corrections, append a new record with `supersedes_id` and the reason in `limitations`; do not rewrite history. Exclude superseded records from analysis.
- Do not aggregate snapshots, overlapping windows, or snapshots together with their derived deltas. Use disjoint comparable observations, or report separate totals. An outcome may link to a measurement but does not change it.
- Treat comparisons as descriptive evidence, not causal model rankings or actual billing. Keep missing or ambiguous observations visible.

## Synthetic example

The example uses deliberately invented figures, dates and IDs. Both captures refer to the same local provider report window, and the task label is context only. Each line is a separate JSON object.

```jsonl
{"version":1,"id":"example-before","kind":"snapshot","recorded_at":"2026-01-15T10:00:00Z","source":{"name":"example-tool","version":"1.0","details":"Fixed UTC day; total as reported"},"scope":{"coverage":"provider","selector":"local example-provider","window_start":"2026-01-15T00:00:00Z","window_end":"2026-01-16T00:00:00Z"},"project":"example","checkpoint":"C1","activity":"implementation","metrics":{"total_tokens":1000},"limitations":["Aggregate provider usage; concurrent work cannot be excluded."]}
{"version":1,"id":"example-after","kind":"snapshot","recorded_at":"2026-01-15T10:30:00Z","source":{"name":"example-tool","version":"1.0","details":"Fixed UTC day; total as reported"},"scope":{"coverage":"provider","selector":"local example-provider","window_start":"2026-01-15T00:00:00Z","window_end":"2026-01-16T00:00:00Z"},"project":"example","checkpoint":"C1","activity":"implementation","metrics":{"total_tokens":1400},"limitations":["Aggregate provider usage; concurrent work cannot be excluded."]}
{"version":1,"id":"example-delta","kind":"delta","recorded_at":"2026-01-15T10:30:00Z","source":{"name":"example-tool","version":"1.0","details":"Difference of matching source-reported totals"},"scope":{"coverage":"provider","selector":"local example-provider","window_start":"2026-01-15T00:00:00Z","window_end":"2026-01-16T00:00:00Z"},"project":"example","checkpoint":"C1","activity":"implementation","baseline_id":"example-before","final_id":"example-after","metrics":{"total_tokens":400},"limitations":["Observed aggregate increase between captures; not isolated checkpoint usage."]}
{"version":1,"id":"example-outcome","kind":"outcome","recorded_at":"2026-01-15T11:00:00Z","source":{"name":"owner","details":"Reported manual acceptance check"},"scope":{"coverage":"checkpoint","selector":"example/C1"},"project":"example","checkpoint":"C1","baseline_id":"example-before","final_id":"example-after","outcome":{"status":"accepted","evidence":"Owner-reported: manual check passed"},"limitations":["No independent verification of the reported result."]}
```

This format is intentionally provisional. Extend it only when repeated use exposes missing information; do not silently reinterpret old fields.
