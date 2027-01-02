# Optional structural retrieval with indxr

[indxr](https://github.com/bahdotsh/indxr) is an optional tool for targeted code navigation. Use it when symbol or dependency discovery is useful, not as a prerequisite, replacement for ordinary search, or authority on project behavior. The owner has reported positive practical experience; no comparative savings or quality claim has been established.

Structural retrieval is part of ordinary engineering work. Use [workflow-diagnostics](agent-skills/workflow-diagnostics/SKILL.md) separately when explicitly requested to measure resource consumption.

## Verified local profile: indxr 0.4.0

Check the installed version and help. The R-05 trial used one-shot, cache-free invocations on disposable sources:

```sh
indxr --version
indxr --help
# ROOT is an authorized source root; SYMBOL is a targeted query.
indxr "$ROOT" --no-cache --symbol "$SYMBOL" --omit-tree \
  --format markdown --detail signatures
indxr "$ROOT" --no-cache --graph json --graph-level file --graph-depth 1 |
  jq -c '.edges[] | {from,to,kind}'
indxr "$ROOT" --no-cache --languages typescript,python \
  --format json --detail summary | jq -c '[.files[] | {path,language}]'
```

Use the smallest relevant root and supported filters; path filters may restrict results without avoiding a wider scan. Bound or filter graph and index output locally before passing it to the agent; do not dump a full repository index into context. In the trial, Markdown honored `--omit-tree`, but JSON still included the tree. Check command status and inspect results before use. If a capability is unavailable, use existing native search/direct reads; do not install or upgrade tools implicitly.

Inspect the original declarations, imports, callers and applicable project contracts before acting. A symbol filter may match substrings; confirm exact names and source locations. An omitted or empty graph edge means no relationship was detected, not that no relationship exists. Prefer direct text search for simple queries and fall back when results are missing, ambiguous or incomplete.

## Index freshness during agent iterations

When using indxr with an iterative coding agent (such as Codex or Claude Code), refresh the index at the start of each iteration before relying on structural results, and again after changes to relevant sources or the working baseline (including edits, renames, generated code, or branch/worktree changes). An iteration can contain several queries against an unchanged source state; do not rebuild gratuitously between those queries. Do not reuse stale results from the previous iteration or another agent's context.

The cache-free one-shot commands above scan the current sources on each invocation and are the initial default. If using a retained index instead, explicitly regenerate or refresh it using the installed version's verified mechanism before the next iteration; verify that it reflects the actual target state. A watcher or successful query alone is not proof of freshness. If freshness is uncertain, use a cache-free query or targeted direct source reads before relying on the result.

## Evidence and limits

- Renaming a TypeScript symbol and its call was reflected on the next cache-free invocation; substring matching also returned the renamed symbol for an old partial query.
- The file graph resolved a relative TypeScript import but missed a Python import present in the index. The symbol graph was empty despite actual calls.
- The tested TypeScript, Python and Markdown sources were indexed. The Elixir witness was not; the Git-ignored TypeScript witness was excluded by default. Coverage is not established for all language constructs or files.
- Cache-free invocations created no index or cache directory in the tested fixture. Incremental cache freshness, real-project performance and resource savings remain unmeasured.

Start with on-demand `--no-cache` to avoid relying on unverified persistent index freshness. Use authorized source roots and respect exclusions and data boundaries; inspect only relevant output. Do not use automatic initialization, wiki generation/writeback, watchers, persistent services, hooks or global configuration for this profile. These are instructions only; no installation or new skill is necessary. Extend the integration if real use reveals a concrete need.
