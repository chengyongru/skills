---
name: workflow
description: "GitHub PRs and worktrees, optional Linear tracking for implementation and repair, nanobot WebUI and WezTerm checks, process probes, Statechart and Reframe. Use $workflow with a specific operation."
---

# Workflow

Open only the matching procedure. For ordinary coding, design, investigation or writing without a matching operation, no workflow is needed.

| Operation | Procedure |
|---|---|
| GitHub PR or branch worktree | [GitHub](routes/pr.md) |
| Formal implementation or repair with authorized Linear tools, unless opted out | [Linear tracking](references/linear.md) before implementation |
| Verify a change in HKUDS/nanobot or a confirmed fork | [Project checks](projects/nanobot/workflow.md) |
| Exercise subprocess lifetimes or use the PowerShell capture tools | [Process probes](workflows/verify/public/workflow.md) |
| `statechart`, `create-formal-verification-skill` or `maintain-formal-verification-skill` | [TLA+ and TLC](workflows/verify/statechart/workflow.md) |
| `reframe` a project description in industry terms | [Reframe](workflows/investigate/reframe/workflow.md) |
| `sharpen`, `ketchup`, `recall`, `pause` or `pickup` | [Shortcuts](references/shortcuts.md) |

`<skill>` is the directory of the selected workflow. Run helpers by absolute path against the target repo, with `python -B` for Python. Keep outputs outside the installed package.
