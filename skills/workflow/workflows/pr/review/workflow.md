# Review a GitHub snapshot

1. For CI, mergeability, labels and changed files, run `python -B <skill>/scripts/pr_context.py <PR> --repo <OWNER/REPO> --format json`.
2. Pin the requested head SHA and base. Compare `git diff <merge-base-sha> <head-sha>` using `git merge-base <base-ref> <head-sha>`. For dirty or shared checkouts use `git show <head-sha>:<path>`. Do not claim local changes or their test results belong to that commit. Reuse the [branch worktree](../worktree/workflow.md) if a checkout is needed and permitted.
3. Return findings and a merge recommendation in chat. A review request alone never publishes a review.
4. For explicit publication, recheck the head, [anchor changed lines](references/line-comments.md) and [submit one review](references/github-submission.md) with the authorized event. Stop if the head changed.
