# GitHub PRs and worktrees

Use `gh` against the confirmed repository. Choose by the requested result.

- A question, status check or review alone is read-only. A local preview stops before commit or publication.
- When the user or a standing agreement requests a PR, use a dedicated worktree, verify, commit, push and open or update it without asking at each step. Follow CI on the latest head.
- A push alone never authorizes rewriting history, posting reviews, merging or cleanup. Use existing grants for the specific target. Ask only for the missing decision or permission.

| Operation | Procedure |
|---|---|
| Explain the user problem | [Introduction](../workflows/pr/explain/workflow.md) |
| Check status, follow CI or investigate a failure | [CI and readiness](../playbooks/pr/babysit.md) |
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
