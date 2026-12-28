# ccusage reference

[ccusage](https://ccusage.com/) is an optional measurement source, not a requirement or a billing authority. Use the installed version or an owner-provided report. Do not install or update it automatically. Check the installed version and help before relying on examples: commands, log formats and JSON layouts can change.

Recent documentation describes focused Codex reports and marks Codex log support as experimental. Unified reports may combine several supported local agent sources. Do not assume either report includes ChatGPT web conversations, all executions or remote usage.

## Example collection

For a compatible installed version:

```sh
ccusage --version
ccusage codex daily --json --no-cost --offline
ccusage codex session --json --no-cost --offline
```

Use the unified `ccusage daily --json --no-cost --offline` only when combined local usage is actually the desired scope. Use the documented date filters (for example, `--since 20260115 --until 20260115`) for a fixed report window when useful. Verify effective timezone, source selection, report options and data location without disclosing sensitive paths. If a flag is unsupported, check local help and use an equivalent authorized report or state the limitation. Do not silently drop offline operation or change the report scope.

Prefer the report JSON and deterministic extraction and subtraction. Do not scrape a rendered table if structured output is available. If only a manually supplied total is available, retain it as an owner-reported observation with its limitations.

## Interpretation

Inspect the actual output shape and installed version's documentation. Examples of JSON token fields include `totalTokens`, `inputTokens`, `outputTokens`, `cacheReadTokens` and `cacheCreationTokens`; reasoning output may be reported in a breakdown. Preserve available fields and definitions according to [measurement records](measurement-records.md). Do not combine breakdowns with their enclosing totals or infer that cache and reasoning fields are disjoint from other totals. Missing fields are unknown.

For before/after measurements, use the same compatible command, window and configuration. A machine-wide or provider-wide delta may include unrelated or diagnostic activity; a session report is preferable only when session identity and scope are reliable. Never attribute all usage automatically to the current project. No Git commit-to-session mapping is required.

Reported or calculated cost fields are not a measurement of actual subscription charges, credits or allowance. Exclude cost fields where supported and use token observations only. Avoid strict thresholds, automatic model switches and diagnostic recommendations that weaken required verification.

## Upstream references

- [Codex source](https://ccusage.com/guide/codex/)
- [Command-line options](https://ccusage.com/guide/cli-options)
- [JSON output](https://ccusage.com/guide/json-output)
