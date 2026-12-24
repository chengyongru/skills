# Open a PR

1. Check the target repo, base, pushed head SHA and diff. Reuse an existing PR for that branch and target. For a [stack](../coordinate/autopilot-stack.md), target the actual parent.
2. Follow the repo's template and title convention. Otherwise explain the problem, change and verification briefly. Link relevant issues and use the right [Linear relationship](../../references/linear-pr-links.md).
3. When authorized and no PR exists, use `gh pr create --repo <OWNER/REPO> --base <base> --head <head> --title <title> --body-file <file>`. Add `--draft` for a requested draft.
4. Read back the URL, state, base, head and raw body. [Follow CI](babysit.md) for that head unless the user asked to stop at publication.
