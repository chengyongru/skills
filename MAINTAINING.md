# Nanobot Workflows: maintainer guide

[English](MAINTAINING.md) | [简体中文](MAINTAINING.zh-CN.md)

For maintainers. For installation and first use, see the [README](README.md).

## Upgrade to 2.x

- [The index](skills/workflow/SKILL.md) is the only entry. Replace prompts for retired coding, investigation, writing or orchestration methods with the task itself. Check scheduled prompts for direct paths. The [nanobot checks](skills/workflow/projects/nanobot/workflow.md) apply to that repo and confirmed forks only.
- Check the active path with `SkillsLoader(workspace).list_skills()`. Same-name workspace skills override plugins. Compare local edits and back up the plugin and any standalone installation outside discovery before migration. Never move the source behind a link.
- Replace the entire reviewed package, not individual files. Re-enable after review, then verify the source and `$workflow` invocation. Leave existing external state untouched.

Run the shared helper from its installed path with `-B` to avoid writing bytecode:

```text
python -B "<plugin-root>/skills/workflow/scripts/workflow.py" paths
```

`paths` prints external settings and task directories without writing state. `log` appends sanitized TSV rows to an external log. `worktrees --repo <repo>` reads registered worktrees without fetching or deleting them.

## Verify changes

Use Python 3.11+ and Git in a separate source workspace:

```text
python -B -m unittest discover -s tests -v
python -B -m unittest discover -s skills/workflow/workflows/pr/worktree/tests -v
```

When a compatible nanobot installation is available, package tests run the native loader test; otherwise they explicitly skip it. Native integration checks should use the target nanobot's environment.

### Statechart helpers

Use an isolated copy, not the installed package, for npm dependencies and test state. On Windows and Linux, with Node 24, Python 3.11+, and Java 11+ available:

```powershell
$source = (Resolve-Path 'skills/workflow/workflows/verify/statechart').Path
$run = Join-Path ([IO.Path]::GetTempPath()) ('statechart-check-' + [guid]::NewGuid())
Copy-Item -Recurse -LiteralPath $source -Destination $run
$env:STATECHART_PYTHON = (Get-Command python).Source
$tool = python -B "$run/scripts/tlc-tool.py" --cache "${run}-tools" | ConvertFrom-Json
$env:TLA2TOOLS = $tool.path
npm ci --prefix "$run/scripts" --ignore-scripts --no-audit --no-fund
$env:NODE_OPTIONS = '--disable-warning=ExperimentalWarning --import=' + ([uri]"$run/scripts/test/host.mjs").AbsoluteUri
npm --prefix "$run/scripts" test
python -B -m unittest discover -s "$run/scripts/tests" -v
```

The tools cache is outside `$run` because the helper treats the workflow copy itself as immutable. The source package and its installed copy must remain unchanged. The full Node suite includes real TLC comparisons, corpus reports/charts, parser fuzzing, and rendering. POSIX shell/signal cases run only there; the Python suite exercises portable timeout, cancellation, abrupt parent exit, and surviving-descendant cleanup with real processes. Missing TLC/Node is not a successful integration check. Retain failing logs and report local and CI results separately.

## License and provenance

- Original skills and integration: Copyright (c) 2026 chengyongru, MIT.
- pstack-derived content: Copyright (c) 2026 Lauren Tan, MIT; baseline `cursor/plugins/pstack` v0.15.25, pinned to commit `99743e9c151c8537cbbf1f98bb38f34ef3368453`. Selected later refinements are recorded separately in `sources.pstack.selective_updates` in the provenance file.
- Full details: [LICENSE](LICENSE), [upstream MIT notice](LICENSES/pstack-MIT.txt), [third-party notices](THIRD_PARTY_NOTICES.md), and [provenance](provenance.json).
