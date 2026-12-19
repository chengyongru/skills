# GitHub PRs and worktrees

Use `gh` against the confirmed repository. Status, explanation and review are read-only unless the user requests a specific mutation. A push does not authorize rewriting history, posting reviews, merging or deleting worktrees.

| Operation | Procedure |
|---|---|
| Explain the user problem | [Introduction](../workflows/pr/explain/workflow.md) |
| Check CI, conflicts and open threads | [Babysit](../playbooks/pr/babysit.md) |
| Review a snapshot or publish an authorized review | [Review](../workflows/pr/review/workflow.md) |
| Fix an existing PR | [Fix](../workflows/pr/fix/workflow.md) |
| Sync the head branch | [Rebase](../workflows/pr/rebase/workflow.md) |
| Inspect or update labels | [Labels](../workflows/pr/labels/workflow.md) |
| Edit title/body or verify public attachments | [Metadata](../workflows/pr/metadata/workflow.md) |
| Start or reuse a branch checkout | [Worktree](../workflows/pr/worktree/workflow.md) |
| Inventory or clean up worktrees | [Cleanup](../playbooks/pr/worktree-cleanup.md) |
| Publish a PR | [Open](../playbooks/pr/opening-a-pr.md) |
| Prepare dependent PRs | [Stack](../playbooks/coordinate/autopilot-stack.md) |
| Merge approved PRs | [Shipping](../playbooks/pr/shipping.md) |
