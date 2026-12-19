# Statechart

`$workflow statechart` runs TLC on a bounded TLA+ model and produces Mermaid paths. It does not check implementation source directly.

1. Check [tool versions and pinned TLC](references/tools.md). Keep dependencies, models and output outside the installed plugin. Downloads require authorization.
2. Record source snapshot, property, action-to-code mapping, bounds, fairness and omissions. Follow [model and chart semantics](references/model-and-view.md). A `--view` file is executable code; use only a reviewed, authorized view.
3. Set `TLA2TOOLS` to the verified JAR and run from the model directory with a new output directory:

```text
node --disable-warning=ExperimentalWarning <skill>/scripts/statechart.ts SPEC.tla --config SPEC.cfg --out <new-output-dir> --timeout 120
```

`--cancel-file FILE` cancels when the file appears. Exit `0` means checked properties hold in the explored model, `1` a violation, `2` setup/checker failure, `124` timeout, `130` cancellation, `143` termination. Only `0` and `1` publish `report.md` and raw TLC output.

Read every rule including **Rules not checked**. Show `chart.mmd` if generated, including loops in temporal failures. [Render locally](references/render.md) only for an image request. Replay counterexamples against the code to distinguish a real bug from a model mismatch. Report any incomplete exploration or missing replay.

For a reusable check, [create](../../authoring/create-formal-verifier/workflow.md) or [maintain](../../authoring/maintain-formal-verifier/workflow.md) the source mapping and rerun command.
