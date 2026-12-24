# Merge PRs

1. Merge only when requested. Verify the target and use the agreed or established repository strategy. Check [readiness](babysit.md), draft status and acceptance evidence for the exact head and base.
2. For a [stack](../coordinate/autopilot-stack.md), proceed from the lowest unmerged dependency. Stop at the first unmet requirement. Never merge into an unmerged parent by mistake.
3. Immediately before each merge, recheck head, base and required checks. Revalidate affected checks after drift. Use `gh pr merge <PR> --repo <OWNER/REPO> --match-head-commit <sha>` with the agreed strategy. Do not bypass protections or enable auto-merge implicitly.
4. Read back `gh pr view <PR> --json state,mergedAt,baseRefName,headRefOid,mergeCommit`. Follow a queued merge to its actual outcome. Verify integration on the target, then complete any agreed post-merge checks or local update. A merge does not authorize a release.
