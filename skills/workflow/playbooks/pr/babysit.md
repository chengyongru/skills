# PR readiness

`check` (default) is a single read-only pass. `threads-only` handles requested review threads. `drive` permits the requested fixes, not landing or ongoing monitoring.

1. Use `gh pr view`, `gh pr checks` and paginated `gh api` reads for reviews and unresolved threads. Record base and head SHA. Unknown mergeability, missing thread access or pending checks are not green.
2. Check conflicts first. A stale or conflicted branch needs a separate [rebase](../../workflows/pr/rebase/workflow.md) decision. For a stack, identify the lowest blocked dependency.
3. Check each unresolved claim against the current head. Attribute CI failures to the actual tested base/head and logs. Rerun only an authorized, diagnosed transient failure.
4. Route requested [fixes](../../workflows/pr/fix/workflow.md) separately from publishing replies or resolving threads. For authorized replies, use `gh api --input` with a JSON file. Recheck affected threads and CI on the final head. Stop at ready, pending approval or the first blocker.
