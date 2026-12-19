# Update an existing PR

1. Reuse the [worktree](../worktree/workflow.md) attached to the PR head branch. Confirm head repo, branch, upstream, SHA and local changes. Preserve the author's work.
2. Apply the requested fix there. Use the target repo's checks. Without commit and push authorization, leave the local result.
3. Push normally to the existing head, confirm `headRefOid`, then [sync stale title/body](../metadata/workflow.md) within scope. Read CI for the new head. A rejected push is not permission to [rebase](../rebase/workflow.md) or force-push.
