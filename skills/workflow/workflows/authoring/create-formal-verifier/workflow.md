# Create a reusable formal check

`$workflow create-formal-verification-skill` writes to the requested project or standalone verifier directory, not the installed plugin.

1. Record the property, bounds, fairness, assumptions, omissions, exact source revision and dirty-file hashes. Map each action to source files, symbols and atomic boundaries.
2. Provide the command, workdir, dependency versions, timeout, output and cleanup. For TLA+ use [Statechart](../../verify/statechart/workflow.md).
3. Run the baseline and a broken variant in isolation. For a separate model, map the mutation into the model too. Confirm the check rejects it and rerun the original. Record the result and [sync point](../maintain-formal-verifier/workflow.md). An unexecuted verifier is a draft.
