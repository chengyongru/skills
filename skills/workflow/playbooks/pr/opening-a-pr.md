# Open a PR

1. Check the target repository, base branch, pushed head SHA and diff. Use the repository's PR template and title convention. Otherwise use `type(scope): subject` and omit empty sections from `Why`, `What changed`, `Scope`, `Tradeoffs`, `Blast Radius`, `Verification`. Link the actual evidence for that head and any [Linear Issue](../../references/linear-pr-links.md).
2. Publish only when requested. Use `gh pr create --repo <OWNER/REPO> --base <base> --head <head> --title <title> --body-file <file>`; add `--draft` for a requested draft. For a [stack](../coordinate/autopilot-stack.md), target the actual parent.
3. Read back the URL, state, base, head and raw body. Opening a PR starts no watcher, review or merge.
