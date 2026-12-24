# CI and PR readiness

Status alone means one read-only snapshot. For readiness, check conflicts, reviews, unresolved threads and required approvals against the current head and base. Use `gh pr view`, `gh pr checks` and paginated thread queries. Missing access or pending checks are not passes.

## Follow the latest head

After opening a PR or pushing a new head, follow CI until it passes or a concrete blocker remains, unless asked to stop earlier. A request to monitor alone grants no writes.

- Match runs to the PR, head and tested base. Wait on the actual run with `gh run watch` or equivalent, then recheck all checks on the latest head. A timeout, empty first result or superseded run is not a verdict. Verify whether CI applies.
- Inspect failed job logs even for apparently unrelated failures. [Fix and verify](../../workflows/pr/fix/workflow.md) within scope and follow the new SHA. Rerun only failed jobs, once, with authorization and evidence of an unrelated transient failure. Keep authorized shared CI repairs in a separate PR.
- If the base moved, check the actual impact. For conflicts, [rebase](../../workflows/pr/rebase/workflow.md) when covered. In a stack, start at the lowest blocked dependency.
- A missing merge approval need not block independent checks. When blocked, identify the run, evidence and what's missing. Don't promise unattended follow-up without a verified handoff.

Continue any remaining delivery steps. Replies, thread resolution and merge each need authorization. For replies use `gh api --input` with a JSON file.
