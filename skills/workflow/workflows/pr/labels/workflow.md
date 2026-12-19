# PR labels

Use the remote API, no checkout. The helper manages existing labels, not the repository taxonomy.

```bash
python -B <skill>/scripts/pr_label.py inspect <PR> --repo <OWNER/REPO> --format markdown
python -B <skill>/scripts/pr_label.py update <PR> --repo <OWNER/REPO> --add <label> --apply --format markdown
```

Omit `--apply` for a plan. For inferred labels use the repo's policy and descriptions. Use `--exclusive-prefix` only for an established exclusive family where every other match conflicts. Otherwise use exact `--remove` values. The helper rereads labels and verifies unrelated ones were preserved.
