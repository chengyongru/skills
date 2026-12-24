# Nanobot Workflows

English | [简体中文](README.zh-CN.md)

Use [`$workflow`](skills/workflow/SKILL.md) for GitHub PRs and worktrees, Linear tracking, nanobot verification, Statechart and Reframe. Ordinary coding, investigation and writing need no workflow.

## Install and enable

Requires nanobot with **Agent Plugins v1** and `$skill-name` invocation. Send the following to the target instance.

```text
Install the nanobot-workflows Agent Plugin from https://github.com/chengyongru/skills into this nanobot instance.

1. Confirm the instance, config path, agent workspace and Agent Plugins v1 support. Stop if ambiguous or unsupported.
2. Clone into a temporary directory outside plugin discovery. Record the commit SHA. Review the README, plugin.json, licenses, provenance and applicable helpers. Do not run installation scripts.
3. Check existing installations and same-name workspace skills. Do not overwrite local changes or source trees. Explain paths and impact and ask before migrating.
4. Copy only plugin.json, skills/, LICENSE, LICENSES/, THIRD_PARTY_NOTICES.md, provenance.json, third_party/, README.md, README.zh-CN.md, MAINTAINING.md and MAINTAINING.zh-CN.md to <agent-workspace>/plugins/nanobot-workflows/. Preserve config, credentials, models, profile and memory.
5. Verify the plugin provides workflow and report the path, commit, conflicts and enabled state. Leave activation to me. Keep the Gateway running.
```

In WebUI **Apps**, switch the filter from **Ready** to **Apps**, review **Nanobot Workflows** and enable it. Updates require renewed approval. Same-name workspace skills take precedence. [Check the active source](MAINTAINING.md) when migrating.

## Use

```text
$workflow Explain the user problem behind PR #123 without reviewing the implementation.
$workflow Check CI and unresolved threads for PR #123 without posting.
$workflow Fix the failing test on PR #123, push the fix and follow CI. Don't merge.
$workflow Verify nanobot WebUI chat replay after refresh.
$workflow reframe We combine requests into one batch but send each caller a distinct result.
```

- Asking for status gives a read-only snapshot. After opening a PR or pushing changes, the assistant follows CI on the latest commit and investigates failures unless you set an earlier stopping point. This does not install a background service.
- Your instructions and standing permissions determine what can change. A local rebase stays local. If you already authorized updating that PR by rebase, the assistant verifies the branch and pushes with an explicit lease. Merging requires its own authorization.
- For work tracked in Linear, the assistant reuses a matching Issue and creates one only after a successful search with a clear destination. You can opt out. Discussions and read-only reviews do not create Issues.
- `reframe` checks industry terms against real examples and rewrites your description. `sharpen` rewrites a task without executing it, `ketchup` summarizes progress and pending decisions, `recall` retrieves prior work, and `pause` and `pickup` handle handoffs.
- [`statechart`](skills/workflow/workflows/verify/statechart/workflow.md) checks bounded TLA+ models with TLC and shows Mermaid paths. `create-formal-verification-skill` and `maintain-formal-verification-skill` manage rerunnable checks. Supply [Node, Python, Java and TLC](skills/workflow/workflows/verify/statechart/references/tools.md) separately. Results cover only the explored model and bounds. Check counterexamples against the implementation.
