# Rebase a PR

Local rebase stops after verification. If the request or a standing grant covers rewriting this remote PR branch, carry it through publication and CI without a second prompt. Ordinary push permission is insufficient.

1. Verify the base and head repositories, branches and SHAs. Reuse the attached [worktree](../worktree/workflow.md). Check its upstream, push destination, local changes and commits. Preserve unrelated work. Record the verified remote head **before** rewriting.
2. Rebase onto the fetched base. For a [stack](../../../playbooks/coordinate/autopilot-stack.md) whose parent was rewritten, use `git rebase --onto <new-parent> <old-parent>` on the child. Replay only its own commits.
3. Resolve mechanical conflicts, preserving base behavior and intended PR changes. Inspect the staged result. Ask when the resolution needs a product or ownership decision. Abort only your own rebase if abandoning it.
4. Compare old and new commit ranges with `git range-diff`, inspect the three-dot diff, run `git diff --check <base>...HEAD` and focused checks.
5. For an authorized remote rewrite, recheck the head remote, user-owned feature branch and saved old SHA. Never overwrite unknown commits or rewrite a protected or default branch. Push just that ref.

```bash
ref="refs/heads/${branch:?}"
git push --no-follow-tags --force-with-lease="$ref:${old_sha:?}" "${head_remote:?}" "HEAD:$ref"
```

On rejection inspect what changed. Never just refresh the lease. After a push verify the remote and PR head/base, recheck dependent PRs and [follow CI](../../../playbooks/pr/babysit.md).
