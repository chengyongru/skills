---
name: workflow
description: "Engineering workflows for maintaining software projects: investigate and explain problems, design and change code or UI, maintain GitHub PRs, verify behavior, write technical prose, coordinate bounded work, and use Herdr. Select a domain, then load only the relevant workflow. Use $workflow with a task or match a clear request."
---

# Workflow

Read the [runtime contract](references/runtime.md), then choose one domain below for the current request. Read that domain's route and only the matching workflow or playbook. A named method narrows the task; it does not activate the rest of its domain.

| Requested outcome | Read next |
|---|---|
| Understand, triage, explain, recall, sharpen a task, or reframe a project description | [Investigate](routes/investigate.md) |
| Design, implement, fix, simplify, improve performance, or refine UI | [Code](routes/code.md) |
| Inspect or maintain a GitHub PR, branch, or worktree | [PR](routes/pr.md) |
| Prove behavior, inspect evidence, or assess a measurement | [Verify](routes/verify.md) |
| Write or revise documentation, comments, or technical prose | [Writing](routes/writing.md) |
| Coordinate parallel work, a longer plan, or a handoff | [Coordinate](routes/coordinate.md) |
| Configure or improve workflows and author verification skills | [Authoring](routes/authoring.md) |
| Open a Herdr pane or explicitly delegate to scode | [Environment](routes/environment.md) |

For a small task, use the shortest matching workflow directly. For large, cross-cutting, or unattended work, use the Coordinate route to design the workflow first. Load additional domains only when those phases are reached; do not read every route, enumerate all workflows, or preload the principles catalog.

## Establish scope

1. Establish the [target project](references/project.md), its instructions and toolchain, the requested result, existing changes, and a falsifiable completion check.
2. Treat investigation, status, review, and planning as read-only unless the request also authorizes edits. Follow any user checkpoint before implementation.
3. For formal development or repair with exposed Linear tools, load [optional task tracking](references/linear.md) before implementation; without those tools, skip the integration.
4. When explaining a mechanism or introducing a PR, load [behavior-first explanation](references/explanation.md). Do not preload it for unrelated work.
5. Use the selected workflow's concrete helpers and verification path. Resolve relative resources against the document containing the reference. In a leaf workflow, `<skill>` means that document's directory; pass absolute helper paths and an explicit target repository/workdir.
6. Read a linked method or [principle](references/principles.md) when its decision is relevant.
7. Report the result and relevant checks concisely. Include artifact references and next steps when useful.

Use `$workflow <task or method>` and follow its links to the internal documents.
