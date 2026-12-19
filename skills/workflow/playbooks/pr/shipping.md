# Merge PRs

1. Confirm the requested PRs, target and merge strategy. Check [readiness](babysit.md), reviews, draft status, required approvals and acceptance evidence for the exact head and base. A readiness question does not authorize merging.
2. For a [stack](../coordinate/autopilot-stack.md), proceed from the lowest unmerged dependency. Stop at the first unmet requirement. Never merge into an unmerged parent by mistake.
3. Immediately before each merge, recheck head, base and required checks. Revalidate affected checks after drift. Use `gh pr merge <PR> --repo <OWNER/REPO> --match-head-commit <sha>` with the agreed strategy. Do not bypass protections or enable auto-merge implicitly.
4. Read back `gh pr view <PR> --json state,mergedAt,baseRefName,headRefOid,mergeCommit`. Queued is not merged. Verify integration into the target before moving on. Retargeting, rebasing and remote history updates are separate operations.
