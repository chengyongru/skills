# Update an existing PR

1. Reuse the [worktree](../worktree/workflow.md) attached to the PR head branch. Confirm head repo, branch, upstream, SHA and local changes. Preserve the author's work.
2. Apply the fix and run the target repo's checks. Respect local-only scope. If delivery covers publication, commit and push normally to the existing head. On rejection inspect the remote before considering an authorized [rebase](../rebase/workflow.md).
3. After pushing, confirm `headRefOid`, [sync stale title/body](../metadata/workflow.md) within scope and [follow CI](../../../playbooks/pr/babysit.md) on the new head.
