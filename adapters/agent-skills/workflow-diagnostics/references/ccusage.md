# ccusage reference

[ccusage](https://ccusage.com/) is an optional measurement source, not a requirement or a billing authority. Use the installed version or an owner-provided report. Do not install or update it automatically. Check the installed version and help before relying on examples: commands, log formats and JSON layouts can change.

Recent documentation describes focused Codex reports and marks Codex log support as experimental. Unified reports may combine several supported local agent sources. Do not assume either report includes ChatGPT web conversations, all executions or remote usage.

## Example collection

For a compatible installed version:

```sh
ccusage --version
ccusage codex session --help
# SESSION_ID must be explicitly established from authorized local evidence.
ccusage codex session --id "$SESSION_ID" --json --no-cost --offline
# Use a fixed report window for aggregate measurement when intended.
ccusage codex daily --since 20260115 --until 20260115 --timezone UTC --json --no-cost --offline
```

Use the unified `ccusage daily --json --no-cost --offline` only when combined local usage is actually the desired scope. Use the documented date filters (for example, `--since 20260115 --until 20260115`) for a fixed report window when useful. Verify effective timezone, source selection, report options and data location without disclosing sensitive paths. If a flag is unsupported, check local help and use an equivalent authorized report or state the limitation. Do not silently drop offline operation or change the report scope.

Prefer the report JSON and deterministic extraction and subtraction. Do not scrape a rendered table if structured output is available. If only a manually supplied total is available, retain it as an owner-reported observation with its limitations.

## Verified local profile: cached Bun invocation

The R-05 synthetic trial used ccusage 20.1.8 through Bun 1.5.0. The owner's cached unversioned invocation worked with `--no-install`; an explicit `ccusage@20.1.8` selector did not in that environment. Check the actual version and local help each time the profile changes. Do not fetch a missing package, upgrade it, or assume another version has the same output shape.

```sh
bunx --no-install ccusage --version
bunx --no-install ccusage codex session --help
```

The trial accepted a full UUID from authorized local session metadata and the canonical report ID; prefixes, unknown IDs and ambiguous UUIDs failed. The targeted report was a single JSON object with `sessionId`; the unfiltered Codex session report had a `.sessions` array. Use the latter only sparingly, locally, to resolve identity and coverage. A successful canonical lookup can still select only one representation of divergent active and archived rollouts. Resolve that coverage conflict before calculating a definitive delta.

For this profile, set `SESSION_ID` to the verified canonical report ID. Set `CODEX_ROOT`, `INDEX_DIR` and `CCUSAGE_CONFIG` to authorized local locations (the index may be written by the tool). Use a known effective configuration; the synthetic trial used an empty JSON configuration in its disposable directory. This is a local shell example based on that trial, not a required setup or universal JSON parser.

```sh
report=$(env CCUSAGE_TELEMETRY_DISABLED=1 CCUSAGE_INDEX_DIR="$INDEX_DIR" \
  CODEX_HOME="$CODEX_ROOT" bunx --no-install ccusage codex session \
  --id "$SESSION_ID" --timezone UTC --json --no-cost --offline \
  --config "$CCUSAGE_CONFIG") &&
printf '%s\n' "$report" | jq -cse --arg id "$SESSION_ID" '
  select(length == 1) | .[0] |
  select(type == "object") |
  select(.sessionId == $id and .totalTokens != null) |
  {total_tokens: .totalTokens, uncached_input_tokens: .inputTokens,
   cache_read_tokens: .cacheReadTokens, output_tokens: .outputTokens,
   reasoning_output_tokens: .reasoningOutputTokens} |
  with_entries(select(.value != null)) |
  select(all(.[]; type == "number" and . >= 0 and . == floor))'
```

Inspect exit status and stderr locally and retain only sanitized limitations; error messages and telemetry-status output may contain identifiers or private paths. Do not expose raw reports, raw session identifiers or such diagnostics to the agent. The per-command telemetry setting and offline mode were checked in R-05; no global configuration change is needed. This is not a general proof of no network egress. For a different version verify equivalent privacy settings and scope before running it.

In the tested version and witness, `inputTokens` denotes uncached input, cache reads are separate, reasoning is included in output, and the reported total is preserved directly. The extraction omits absent/null optional metrics; if the report is not a single object or the identity, required total or present metric is invalid it fails rather than substituting zero. Recheck semantics and shape on other versions/sources. With compatible compact snapshots in `before` and `after`, the following derives a delta only for equal sets of validated metric keys:

```sh
jq -cen --argjson before "$before" --argjson after "$after" '
  select(($before|keys)==($after|keys)) |
  reduce ($before|keys[]) as $k ({}; .[$k]=$after[$k]-$before[$k]) |
  select(all(.[]; . >= 0))'
```

Keep snapshot/delta persistence optional under [measurement records](measurement-records.md), with an authorized private destination and stable selectors. The trial confirmed a synthetic 160-to-200 total and delta 40, but not production completeness, forks, compaction, delayed writes, remote usage or diagnostic overhead. A valid session increase may include unrelated work. Capture twice only when a concrete checkpoint question justifies the effort.

## Capture and scope compatibility

- Establish the intended report before execution. Prefer exact session selection if the installed version supports it and the session ID is reliably known. Keep any raw identifier local; record a stable private selector or pseudonym that permits matching later captures. A missing, ambiguous or unmatched identifier is not a zero result. Do not infer identity from Git commit time, current working directory, or project label; do not fall back silently to daily or provider totals.
- Record tool and source CLI versions where available, effective query, timezone and date/window boundaries, selected data roots or rollout scope (pseudonymized where necessary), applicable configuration and source semantics in the existing record fields. Verify compatibility rather than assuming equal command strings imply equal data selection. Do not modify environment-wide settings or read unauthorized log locations.
- Capture the command exit status and inspect diagnostic output/warnings separately from the JSON payload. Do not suppress warnings. A successful exit or valid JSON alone does not establish completeness. Failed commands, invalid output, missing/ambiguous matches, skipped or unflushed records, unavailable remote usage, duplicated/archived logs, forks or compactions can change coverage. Preserve sanitized limitations; if completeness or attribution cannot be established, exclude affected metrics from definitive comparisons. A partial observation may still be useful if explicitly labeled.
- Extract only the required fields locally with a deterministic parser or available structured filtering. Validate the installed version's actual report shape, unique selection and field semantics first; do not use a universal selector that merges report types or assumes cache fields are disjoint. Keep full reports and raw logs private. Do not pass account identifiers, absolute private paths, prompts, or unrelated session data to the assistant.
- For a before/after comparison, record both capture points and any concurrent work, delayed flushes and diagnostic overhead. If source coverage, configuration or meaning differs, do not produce a definitive delta; retain the snapshots and explain. An exact session delta is still not necessarily a task-only measurement.

## Interpretation

Inspect the actual output shape and installed version's documentation. Examples of JSON token fields include `totalTokens`, `inputTokens`, `outputTokens`, `cacheReadTokens` and `cacheCreationTokens`; reasoning output may be reported in a breakdown. Preserve available fields and definitions according to [measurement records](measurement-records.md). Do not combine breakdowns with their enclosing totals or infer that cache and reasoning fields are disjoint from other totals. Missing fields are unknown.

For before/after measurements, use the same compatible command, window and configuration. A machine-wide or provider-wide delta may include unrelated or diagnostic activity; a session report is preferable only when session identity and scope are reliable. Never attribute all usage automatically to the current project. No Git commit-to-session mapping is required.

Reported or calculated cost fields are not a measurement of actual subscription charges, credits or allowance. Exclude cost fields where supported and use token observations only. Avoid strict thresholds, automatic model switches and diagnostic recommendations that weaken required verification.

## Small compatibility check before relying on a version

Use a disposable, synthetic or owner-authorized local witness; do not seed, edit or copy production logs. Compare reported totals with independently derived expected values for the selected version and source. These are illustrative input conditions, not claims about a particular ccusage JSON schema:

| Condition | Expected disposition |
| --- | --- |
| Exact selected session; known compatible totals 1000 then 1400 | Preserve both snapshots; delta 400 for that scope. |
| No matching session, multiple matching identities or an unrelated project label | Attribution unknown; no task delta or zero substitution. |
| Cumulative usage observations 100, 160, 200 for one sequence, versus incremental observations 100, 60, 40 | Each totals 200 under its stated semantics; do not sum cumulative observations to 460. |
| Cached input 80 is explicitly a subset of input 100 | Non-cached input is 20, not 100; if semantics are unknown, omit derived metrics. |
| Duplicate active/archive representation, forked history or compaction coverage | Check source-supported deduplication and expected coverage independently; do not count duplicated history or claim completeness when uncertain. |
| Nonzero exit, malformed JSON, warning affecting coverage, or changed selector/configuration | Report the issue, preserve usable observations with limitations, and withhold affected definitive comparisons. |

Document which cases were actually exercised and which are not applicable or remain unverified. If installed source behavior does not match the witness, use only defensible metrics or leave measurement unknown. Retain the existing profiler only if a demonstrated gap warrants it; no mandatory second parser or Git-to-session mapping.

## Upstream references

- [Codex source](https://ccusage.com/guide/codex/)
- [Command-line options](https://ccusage.com/guide/cli-options)
- [JSON output](https://ccusage.com/guide/json-output)
- [Session reports and targeted lookups](https://ccusage.com/guide/session-reports)
- [Configuration files](https://ccusage.com/guide/config-files)
