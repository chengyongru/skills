# PR Metadata

Keep the PR title and description aligned with the actual pushed scope. Do not change code, branches, labels, reviews, merge, closure, or other PR state.

1. Inspect the current metadata:

```powershell
python <skill>\scripts\pr_metadata.py inspect <PR> --repo <OWNER/REPO> --format json
```

2. Compare it with the actual PR diff and repository conventions. Preserve accurate context, valid issue relationships, template sections, checklists, and verification notes. For linked Linear tasks, load [Issue–PR relationship rules](../../../references/linear-pr-links.md); reconcile the relationship with the intended delivery and actual scope, and keep a clickable Issue link with its magic word in the body. Make no change when the metadata remains accurate.
3. Preview the minimal change. For a proposal, return the preview only. Apply and verify an authorized edit, including any [pushed fix](../fix/workflow.md) that requires a metadata update. Respect code-only scope.

```powershell
python <skill>\scripts\pr_metadata.py update <PR> --repo <OWNER/REPO> --title $title --body $body --format markdown
python <skill>\scripts\pr_metadata.py update <PR> --repo <OWNER/REPO> --title $title --body $body --apply --format markdown
```

Omit `--title` or `--body` to preserve that field. Report only material changes.

## Verify public screenshots and GIFs

A `user-attachments/assets/…` link can return 404 even when the rendered image works.

1. Without cookies or authentication, GET `https://api.github.com/repos/{owner}/{repo}/issues/{pr_number}` with `Accept: application/vnd.github.full+json`.
2. Match each expected image by caption and position to its `<img src>` in `body_html`. Fetch the rendered images anonymously and compare their bytes with the local originals. Keep temporary signed URLs out of logs, files and reports.
3. Report matches out of the expected total and identify any missing, unreachable or mismatched images.
