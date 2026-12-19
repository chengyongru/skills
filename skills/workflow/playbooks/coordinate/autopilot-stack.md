# Dependent PRs

- Root targets the agreed trunk. Each child starts at its parent's actual head and targets the parent branch. Use one attached [worktree](../../workflows/pr/worktree/workflow.md) per branch.
- Record base and head SHAs and check each incremental diff against its parent, not just the stack tip. One owner coordinates topology changes. After a parent moves, recheck affected links and CI.
- [Publish](../pr/opening-a-pr.md) only within scope. Return the chain in dependency order and stop before [landing](../pr/shipping.md) unless requested. Retargeting and rewriting branches require their own authorization.
