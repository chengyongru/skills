---
name: workflow
description: "GitHub PRs, CI follow-up and worktrees, optional Linear tracking, nanobot WebUI and WezTerm checks, process probes, Statechart and Reframe."
---

# Workflow

Load only the procedures needed for the requested outcome. Keep the user's scope and existing permissions across steps. Ordinary coding, design, investigation and writing need no workflow.

| Operation | Procedure |
|---|---|
| GitHub PR, CI follow-up or branch worktree | [GitHub](routes/pr.md) |
| Implementation or repair with an applicable Linear team or Issue | [Linear tracking](references/linear.md) |
| Verify a change in HKUDS/nanobot or a confirmed fork | [Project checks](projects/nanobot/workflow.md) |
| Exercise subprocess lifetimes or use the PowerShell capture tools | [Process probes](workflows/verify/public/workflow.md) |
| `statechart`, `create-formal-verification-skill` or `maintain-formal-verification-skill` | [TLA+ and TLC](workflows/verify/statechart/workflow.md) |
| `reframe` a project description in industry terms | [Reframe](workflows/investigate/reframe/workflow.md) |
| `sharpen`, `ketchup`, `recall`, `pause` or `pickup` | [Shortcuts](references/shortcuts.md) |

`<skill>` is the directory of the selected workflow. Run helpers by absolute path against the target repo, with `python -B` for Python. Keep outputs outside the installed package.
